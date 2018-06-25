Kura CloudService and CloudClient APIs are currently quite tied to the Kapua conventions and might not be suitable to support other cloud platforms.
For example the CloudClient enforces the following topic structure for published data messages:

```
#account-name/#device-id/#app-id/<app-topic>
```

where `<app-topic>` can be programmatically chosen by the user.

This structure might be too restrictive for some platforms like AWS, where there is no constraint for publishing topics or might leave too much user freedom on some other platforms, like Azure or Cumulocity, where publishing can be performed only on a small set of well defined topics.

***[CDA] Forgot to mention the new Eclipse IoT namespace ,-)***

Publishing and subscribing on these platforms using a CloudClient might still be possible, but the end user API will feel not so natural.

The current CloudClient API is also tied to the MQTT protocol as can be noticed, for example, by looking at the method parameters of the interface:

```java
public int publish(
  String deviceId,
  String appTopic,
  KuraPayload payload,
  int qos,
  boolean retain) throws KuraException;
```

The fact that the user can specify the MQTT topic in the `publish()` method above can
also compromise application portability across cloud platforms: as previously stated publishing on a specific topic might be allowed on some platforms and prohibited on others.

### Publishers and subscribers

A possible way for addressing the limitations above is the introduction of the **Publisher** and **Subscriber** concepts as a replacement for CloudClient.

#### Publisher

A publisher is a service interface defined as follows:

```java
public interface CloudPublisher {

  public void publish(KuraPayload payload);

}
```

Publisher implementations are closely tied to a particular cloud stack and perform all the necessary conversions to allow publishing `KuraPayload`s on the specific platform.

A Publisher instance allows an application to publish messages using its only method, `publish()`, without specifying any parameters other than the `KuraPayload`.

This implies that the application is not required to explicitly specify a destination for the message, the destination is defined by the Publisher component in some way.

A common pattern for specifying message destination can be defining the publisher implementation as a Factory Component, and obtain destination related information from the service configuration.
For example, a Publisher implementation specific for Kapua can have the following configuration attributes:

 - **cloud.service.pid**
 - **app.id**
 - **app.topic**
 - **qos**
 - **retain**
 - **message.type** (DATA or CONTROL)
 - **priority**

The **cloud.service.pid** parameter identifies the cloud stack that will be used by the publisher.
Most of the other parameters are either related to the specific cloud platform, like **app.id**, **app.topic** and **message.type**, or to the MQTT protocol, like **qos** and **retain**.

**CDA: I no longer like the name "Publisher"** as it sounds more of an application than of a service.
I like the term "Destination". An application (a "publisher") will use a "destination" to publish a KuraPayload.
Note how close the idea is to the [MqttTopic](https://www.eclipse.org/paho/files/javadoc/org/eclipse/paho/client/mqttv3/MqttTopic.html) of the Paho Java client. For MQTT, a "destination" represents the topic, QoS a retain the payload will be published on and can also enforce contraints between them.
For example, in the Eclipse IoT namespace, an `event` must be published with QoS set to 1 and retain set to false.

By externalising these details from the application to a configuration, it is possible to make the application unaware of them and therefore more portable across cloud platforms and transport protocols.

If an application is configured to publish all its data through a specific publisher, making it work on another cloud platform is just a matter of binding it to a different publisher via a configuration update: no code changes will be required.

The current flow for publishing messages using a CloudClient is roughly the following:

1. The user creates and/or configures a cloud stack instance including a CloudService.
2. The user binds the application to the CloudService instance.
3. The application programmatically instantiates a CloudClient using the provided CloudService.
4. The application publishes through the CloudClient specifying message destination.

The same flow using publishers will look like this:

1. The user creates and/or configures a cloud stack instance including a CloudService.
2. The user instantiates a new Publisher and binds it to the CloudService.
3. The user configures message destination in Publisher configuration.
4. The user binds the application to the Publisher.
5. The application publishes through the publisher without having to care about message destination.

The new flow requires the user to perform some more configuration steps and makes the application logic simpler.
Some Web UI changes can be considered, in order to make the process as simple as possible for the user.

The fact that an application is not required to specify publishing topic is good for portability, but might be a problem for some applications that need to programmatically construct publishing topic and encode some information on it.

A way for supporting these kind of applications using publishers is to implements some mechanism that allows to replace topic portions with metric values, like the one currently in place in Wires publisher.

If this mechanism is not available, a different publisher instance per topic is required.

#### Subscriber

A subscriber is a service interface defined as follows:

```java
public interface CloudSubscriber {

    public void register(CloudSubscriberListener listener);

    public void unregister(CloudSubscriberListener listener);

}
```

Where `CloudSubscriberListener` is defined as following:

```java
public interface CloudSubscriberListener {

    public void onMessageArrived(Map<String, Object> properties, KuraPayload payload);
}
```

The subscriber is a component tied to a specific cloud stack, like for the publisher.

An application can attach a listener to a subscriber, allowing it to receive messages.

In this case, the message source cannot be specified by the application but is defined by the subscriber instance, for example by retrieving it from its configuration. This is the dual of the way publisher determines message destination.

***[CDA] For the same above reasons, I prefer the term "subscription"*** and an application will listen to a subscription.
Is the subscription lazy (the first registered listener "activates" the subscription) and the last unregistered listener "deactivates" it? 

The `onMessageArrived()` callback also provides a `properties` map, which can be filled by the subscriber with some protocol or platform specific information describing the received message (for example the actual MQTT topic on which the message has been received).

***[CDA] I believe that for MQTT, the properties are well known*** and we must document them somewhere.
However, exposing the properties, for example the topic, to applications, does couple them to a specific cloud dialect.
For MQTT, the only reason why an appliction needs to know the topic of the received message is because of the wildcards in the subscription. For example, a subscription could be in the form `<topic-prefix>/#`. Besides putting the received topic in the properties, the subscription could also put the part(s) of the topic matching the wildcard(s). An application parsing only the matching parts of the topic will be less coupled to a cloud dialect, as in many cases, a cloud platform
only enforces a topic prefix

### Cloudlets

Another field in which the current Kura cloud related APIs can be generalised is related to the Cloudlets.
The APIs and existing implementations can be generalised to allow calling cloudlets from platforms where some flexible enough device control or request response mechanism is in place.

Cloudlet implementations are currently all derived from the same base class, `Cloudlet`, which takes care to handle the invocation of the `doGet()`, `doPut()`, `doPost()` ... methods, and correlating request and response messages. Messages are sent and received through a CloudClient.

***[CDA] More explicitly, Cloudlet only works with control topics*** whose structure is
`$EDC/<account-name>/<device-id>/<app-id>/<method>/<resource-path>` and also expects the identifier of the sender and the correlation identifier in the KuraPayload.

Message encoding, decoding and request and response correlation is specific to the cloud platform. A way for improving portability is to delegate these aspects to some component of the cloud stack, and requiring cloudlet implementations to just implement a callback interface.

A possible API that goes in this direction is the following:

```java
public class CloudletResources {

    private final List<String> resources;

    public CloudletResources(List<String> resources) {
        this.resources = requireNonNull(resources);
    }

    public List<String> getResources() {
        return this.resources;
    }

}
```

```java
public interface CloudletInterface {

    public KuraPayload doGet(CloudletResources reqResources, KuraPayload reqPayload)
    throws KuraException;

    public KuraPayload doPut(CloudletResources reqResources, KuraPayload reqPayload)
    throws KuraException;

    public KuraPayload doPost(CloudletResources reqResources, KuraPayload reqPayload) throws KuraException;

    public KuraPayload doDel(CloudletResources reqResources, KuraPayload reqPayload) throws KuraException;

    public default KuraPayload doExec(CloudletResources reqResources, KuraPayload reqPayload) throws KuraException;

}
```

```java
public interface CloudletService {

    public void register(String id, CloudletInterface cloudlet);

    public void unregister(String id);

}
```

A Cloudlet implementor should now implement `CloudletInterface`, and no longer extend the `Cloudlet` base class.

The functionality provided by the base class is now provided by a `CloudletService` implementation, provided by some component of a cloud stack. This component will take care of request decoding, response encoding and message correlation in an appropriate way for the cloud platform. This component will invoke the `CloudletInterface` methods.

It is responsibility of the `CloudletInterface` implementor to register/unregister itself to/from the available `CloudletService`s. Kura built-in cloudlets can just register themselves to all available `CloudletService`s.

A cloudlet invocation involves the following parameters:

Request parameters:

  - **method**: (GET, PUT, POST, DEL, EXEC) that identifies the `CloudletInterface` method to be called
  - **resources**: An array of strings
  - **request payload**: A KuraPayload

Response parameters:

  - **response payload**: A KuraPayload
  - **status**: A numeric code reporting operation completion state
  - **exception message**: An exception message
  - **exception stack trace**: An exception stack trace

The parameters above are the same involved in current Cloudlet calls.
The **request id** and **requester client id** parameters are no longer part of the API, because are related to the to the way Kapua correlates requests and response.
In the new API, request and response identifiers are not specified and not forwarded to the Cloudlet, this allows the `CloudletService` implementation to adopt the platform specific conventions for message correlation.

The Cloudlet parameters must be present in the request and response messages encoded in some format.
A user that intends to call a Kura Cloudlet, for example through platform-specific REST APIs must be aware of these parameters. The user must supply request parameters in request message and must be able to extract response data from received message.
The actual encoding of these parameters inside the messages depends on the particular platform.

The fact that set of Cloudlet parameters are roughly the same involved in current Cloudlet calls allows existing Cloudlet based applications to continue to work without changes to the protocol.

Some changes to the Cloudlet implementation will be necessary to align to the new API, but it should not be necessary to change external applications that interface to the Cloudlet.

### Class Diagrams

![](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/publisher-subscriber-ui-refactor/pub-sub-diagram.png)

The diagram above shows the interaction between the components of a possible cloud stack that implement the new APIs. The cloud platform considered for the example uses MQTT as transport protocol and does not enforce any particular encoding for the payload.

The `CloudConnectionService` interface defines a component responsible of managing a single cloud connection. This interface provides public API methods for connecting, disconnecting and checking connection state.

The `Publisher` and `Subscriber` implementations should provide the user some way to bind them to a `CloudConnectionService` instance, this allows to select the cloud connection to be used for publishing and subscribing. This can be done for example using a configuration property specifying the pid of the `CloudConnectionServiceImpl` instance.

The implementations of `CloudConnectionService`, `Publisher` and `Subscriber` components for a specific cloud platform will likely know each other, and can make use of internal APIs for publishing and subscribing.
For example in the diagram above, the `CloudConnectionServiceImpl` implementation class provides a non-API platform specific `publish()` method that can be used by the `PublisherImpl` instances to publish their messages.
The parameters of this internal publish method are platform dependent, in the example illustrated by the diagram above, since the platform uses MQTT, the method allows to specify a MQTT topic as a string.

The `KuraPayloadEncoder` and `KuraPayloadDecoder` interfaces provide a way for defining reusable payload encoders and decoders. (e.g KuraProtobufPayloadEncoder, JsonPayloadEncoder... )

Since in this case the cloud platform does not enforce any particular format for the payload, the `CloudConnectionServiceImpl` implementation provides a configuration option that allows the user to choose the payload encoders and decoders to be used.

If the platform enforces a particular format for the payload, the cloud stack should not allow the user to select payload encoding.

![](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/publisher-subscriber-ui-refactor/Cloudlet.png)

The diagram above illustrates the Cloudlet related APIs.

The `CommandCloudApp` component represents a Cloudlet implementation, (in this case the CommandService cloudlet). The component does not extend the `Cloudlet` base class anymore but just implements `CloudletInterface`.

The `CommandCloudApp` found and registered itself to a `CloudletService`.

The implementation of the `CloudletService`, `CloudletServiceImpl` is cloud platform specific and part is of the components of the stack for that platform.
The `CloudletServiceImpl` component is bound in some way to a `CloudletConnectionServiceImpl` of the same stack (`CloudletServiceImpl` and `CloudletConnectionServiceImpl` might also be the same component as well).

![](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/publisher-subscriber-ui-refactor/CloudConnectionServiceFactory.png)

The diagram above illustrates the way in which `CloudConnectionServiceImpl` instances are created through an implementation of `CloudConnectionServiceFactory`, the relationship between  `CloudConnectionServiceFactory` and `CloudConnectionService` is similar to the one between `CloudServiceFactory` and `CloudService`.

Depending on the cloud platform, managing a single connection might require more components than a single `CloudConnectionService` implementation instance. For example a DataService and an MQTTDataTransport.

The `CloudConnectionServiceFactory` implementation provides the `createConfiguration()` method that is responsible of instantiating the `CloudConnectionServiceImpl` instance and the other components necessary for managing a cloud connection given the pid of the `CloudConnectionService`.

The `deleteConfiguration()` method can be used for destroying a `CloudConnectionService` instance and the other associated components instantiated by `createConfiguration()`.

The `getStackComponentPids()` method returns the pids of all components created by `createConfiguration()` that are `ConfigurableComponents` and are associated with the `CloudConnectionService` with the given pid. This allows the Web UI to display these configurations in a dedicated section.

`getManagedCloudConnectionPids()` returns the list of `CloudConnectionService` pids instantiated by the given factory.

In order to implement a cloud stack using the new APIs, the following components should be implemented:

- **CloudConnectionService**: mandatory
- **CloudConnectionServiceFactory**: mandatory
- **Publisher**: optional, needs to be implemented to allow publishing, it is also possible to provide more than one publisher implementation inside a single cloud stack
- **Subscriber**: optional, needs to be implemented to allow subscribing, it is also possible to provide more than one subscriber implementation inside a single cloud stack
- **CloudletService**: optional, needs to be implemented to allow using the Cloudlets from the specific cloud platform.

### Web UI mockups

The mockups below illustrate some possible modifications to CloudServices Web UI section to support creation of Publisher and Subscriber instances in a more convenient way for the user.

#### Proposal 1

![](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/publisher-subscriber-ui-refactor/CloudChanges_p1-1.png)

![](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/publisher-subscriber-ui-refactor/CloudChanges_p1-2.png)

#### Proposal 2

![](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/publisher-subscriber-ui-refactor/CloudChanges_p2-1.png)

![](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/publisher-subscriber-ui-refactor/CloudChanges_p2-2.png)

#### Proposal 3

![](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/publisher-subscriber-ui-refactor/CloudChanges_p3.png)

![](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/publisher-subscriber-ui-refactor/CloudChanges_p3+copy.png)