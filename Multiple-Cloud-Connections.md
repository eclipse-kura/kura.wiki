# Multiple Cloud Connections

## Introduction

Kura 2.0 adds support for multiple cloud connections, enabling scenarios where
a single gateway can be simultaneously connected to multiple cloud platforms
including Eurotech Everyware Cloud, Amazon AWS IoT, Microsoft Azure IoT and
IBM Watson IoT.

A common use case is to have the Kura gateway connected to one platform for
Device Management (configuration and software updates, VPN access)
and to another platform for Data Management (storing and querying telemetry data).

While this might not be the most efficient approach, due to the need of
maintaining two separate TCP connections, from a practical perspective it offers
greater flexibility allowing to get the best features of each platform.

We successfully tested this new feature to create two simultaneous connections
to Everyware Cloud for Device Management and AWS IoT for Data Management.

## Kura APIs for Multiple Cloud Connection

Kura 2.0 introduces the ``CloudServiceFactory`` service interface to plug
new implementations of the Kura ``CloudService`` and takes inspiration from
the OSGi Configuration Admin API to create new component _configurations_
(and and their associated service instances) of a Kura CloudService.

CloudServiceFactory is not limited to cloud connections. For example, _Apache Camel_
will be integrated in Kura through a ``CamelCloudServiceFactory`` that will create
component configurations registering a CloudService in the OSGi framework.
In this way, a Kura app will consistently use the ``CloudService`` and ``CloudClient`` APIs
to publish and receive messages but these messages will be handled by Camel
and hence will take routes defined though Camel configurations.

Finally, a Kura app is able to set a selection filter on the CloudService implementation,
both in its _Declarative Services_ component definition and at runtime.
A Kura app can also select multiple CloudService implementations.

CloudServiceFactory also helps the construction of user interfaces, for example
to select the cloud connection used by a Kura app or to group the cloud
connections' configuration.

## Implementing a CloudServiceFactory 

To plug a new CloudServiceFactory and CloudService, implementors should:

* Create an _OSGi Declarative Services_ component
  * the component will provide the ``org.eclipse.kura.cloud.CloudService`` service
  * the component will provide the ``org.eclipse.kura.configuration.ConfigurableComponent`` service
  * the component will have the attribute ``configuration-policy`` set to "require"
  * the component will have the attribute ``enabled`` set to "true"
  * the component will have the attribute ``immediate`` set to "false"
  * the component will have a Metatype xml file in ``OSGI-INF/metatype`` whose name
    matches the component name
  * the component Metatype's ``Designate`` element will contain a ``factoryPid`` attribute (in addition to the ``pid`` attribute) matching the component name

* Create a new OSGi Declarative Services component providing the ``org.eclipse.kura.cloud.factory.CloudServiceFactory`` service and implementing the details of the cloud connection construction.

## Kura Default CloudServiceFactory

Kura 2.0 provides a default implementation of the CloudServiceFactory based on the
original three-layer ``CloudService/DataService/DataTransportService`` cloud stack.

The ``DefaultCloudServiceFactory`` createConfiguration method creates three new configurations
for the components with the following pids (aka ``component.name`` or ``service.pid`` and informally _Factory PID_):

* org.eclipse.kura.cloud.CloudService
* org.eclipse.kura.data.DataService
* org.eclipse.kura.core.data.transport.mqtt.MqttDataTransport

In the ``createConfiguration`` method we only specify the configuration pid (aka ``kura.service.pid`` - see the Kura ``ConfigurationService``)
for the upper layer, the component with pid ``org.eclipse.kura.cloud.CloudService`` and
we use a convention for the configuration pids of the lower layers.

The configuration pid for the org.eclipse.kura.cloud.CloudService MUST be in the form ``org.eclipse.kura.cloud.CloudService[-ID]``.

For backward compatibility, Kura creates a default connection stack whose configuration pids have the same names of their component pids:

* org.eclipse.kura.cloud.CloudService
* org.eclipse.kura.data.DataService
* org.eclipse.kura.core.data.transport.mqtt.MqttDataTransport

createConfiguration("org.eclipse.kura.cloud.CloudService-2") will create
three new configurations as shown below:

* org.eclipse.kura.cloud.CloudService-2
* org.eclipse.kura.data.DataService-2
* org.eclipse.kura.core.data.transport.mqtt.MqttDataTransport-2

As part of the configurations' creation, the method will also
"link" a layer configuration to its next lower layer configuration by setting, at runtime, a
target filter for the Declarative Service reference specifying the dependency
of a layer component on its next lower layer component.

For example the component definition of ``org.eclipse.kura.cloud.CloudService`` contains
a reference dependency on ``org.eclipse.kura.data.DataService``:

```
<reference name="DataService" 
              interface="org.eclipse.kura.data.DataService" 
              policy="static" 
              cardinality="1..1" 
              bind="setDataService" 
              unbind="unsetDataService"/>
```

In turn, the component definition of ``org.eclipse.kura.data.DataService`` has a 
reference dependency on ``org.eclipse.kura.data.DataTransportService``:

```
<reference name="DataTransportService"
              bind="setDataTransportService" 
              unbind="unsetDataTransportService" 
              cardinality="1..1" 
              policy="static" 
              interface="org.eclipse.kura.data.DataTransportService"/>
```

The createConfiguration method starts from the bottom creating a configuration with pid ``org.eclipse.kura.core.data.transport.mqtt.MqttDataTransport-2``
for the component ``org.eclipse.kura.core.data.transport.mqtt.MqttDataTransport``.
This pid becomes the value of the ``kura.service.pid`` property (thanks to the ``ConfigurationService``).
OSGi (the SCR) will activate the configuration with the default properties of the component Meta Type.

Then a configuration with ``pid org.eclipse.kura.data.DataService-2`` is created.
The configuration is enriched with a ``DataTransportService.target`` property set
to ``"(kura.service.pid=org.eclipse.kura.core.data.transport.mqtt.MqttDataTransport-2)"``.
This configuration will be activated only when the configuration with pid 
``org.eclipse.kura.core.data.transport.mqtt.MqttDataTransport-2`` becomes active.

Finally a configuration with ``pid org.eclipse.kura.cloud.CloudService-2`` is created.
This configuration will have a ``DataService.target`` property set
to ``"(kura.service.pid=org.eclipse.kura.data.DataService-2)"``.

Once created, the stack configurations are persisted to a snapshot file
and it will be automatically recreated upon restarts.

## Creating a Connection

We can see all the above in action by typing the following command in the _OSGi Gogo Shell_:

```
osgi> kura.cloud:createConfiguration org.eclipse.kura.cloud.CloudService-2
```

and inspecting the above components:

```
osgi> ls 
All Components:
ID	State			Component Name			Located in bundle
...
14	Active		org.eclipse.kura.cloud.CloudService			org.eclipse.kura.core.cloud(bid=39)
...
26	Active		org.eclipse.kura.data.DataService			org.eclipse.kura.core(bid=66)
...
27	Active		org.eclipse.kura.core.data.transport.mqtt.MqttDataTransport			org.eclipse.kura.core(bid=66)
```

Inspect the ``org.eclipse.kura.cloud.CloudService`` component:

```
osgi> comp 14
  ...
  Component configurations :
    Configuration properties:
      service.pid = org.eclipse.kura.cloud.CloudService-1467897008856-0
      topic.control-prefix = $EDC
      objectClass = String[org.eclipse.kura.cloud.CloudService,org.eclipse.kura.configuration.ConfigurableComponent,org.eclipse.kura.cloud.CloudPayloadProtoBufEncoder,org.eclipse.kura.cloud.CloudPayloadProtoBufDecoder]
      component.name = org.eclipse.kura.cloud.CloudService
      device.display-name = Kura Emulator
      disable.republish.birth.cert.on.reconnect = false
      service.factoryPid = org.eclipse.kura.cloud.CloudService
      republish.mqtt.birth.cert.on.modem.detect = false
      component.id = 20
      kura.service.pid = org.eclipse.kura.cloud.CloudService
      disable.default.subscriptions = false
      DataService.target = (kura.service.pid=org.eclipse.kura.data.DataService)
      encode.gzip = true
      republish.mqtt.birth.cert.on.gps.lock = false
    Instances:
      org.eclipse.equinox.internal.ds.impl.ComponentInstanceImpl@1df8aeb
    	Bound References:
        String[org.eclipse.kura.position.PositionService]
      		-> org.eclipse.kura.emulator.position.PositionServiceImpl@1ba4c7c
        String[org.eclipse.kura.system.SystemAdminService]
      		-> org.eclipse.kura.core.system.SystemAdminServiceImpl@1f3940a
        String[org.eclipse.kura.configuration.ConfigurableComponent,org.eclipse.kura.data.DataService]
      		-> org.eclipse.kura.core.data.DataServiceImpl@10dfdb7
        String[org.osgi.service.event.EventAdmin]
      		-> org.eclipse.equinox.internal.event.EventComponent@7c4baf
        String[org.eclipse.kura.system.SystemService]
      		-> org.eclipse.kura.core.system.SystemServiceImpl@4cf97e
        String[org.eclipse.kura.net.NetworkService]
      		-> org.eclipse.kura.emulator.net.EmulatedNetworkServiceImpl@18fd5ea
    Configuration properties:
      service.pid = org.eclipse.kura.cloud.CloudService-1467897089525-3
      topic.control-prefix = $EDC
      objectClass = String[org.eclipse.kura.cloud.CloudService,org.eclipse.kura.configuration.ConfigurableComponent,org.eclipse.kura.cloud.CloudPayloadProtoBufEncoder,org.eclipse.kura.cloud.CloudPayloadProtoBufDecoder]
      component.name = org.eclipse.kura.cloud.CloudService
      device.display-name = device-name
      disable.republish.birth.cert.on.reconnect = false
      service.factoryPid = org.eclipse.kura.cloud.CloudService
      republish.mqtt.birth.cert.on.modem.detect = false
      component.id = 32
      kura.service.pid = org.eclipse.kura.cloud.CloudService-2
      disable.default.subscriptions = false
      DataService.target = (kura.service.pid=org.eclipse.kura.data.DataService-2)
      encode.gzip = true
      republish.mqtt.birth.cert.on.gps.lock = false
    Instances:
      org.eclipse.equinox.internal.ds.impl.ComponentInstanceImpl@119723e
    	Bound References:
        String[org.eclipse.kura.position.PositionService]
      		-> org.eclipse.kura.emulator.position.PositionServiceImpl@1ba4c7c
        String[org.eclipse.kura.system.SystemAdminService]
      		-> org.eclipse.kura.core.system.SystemAdminServiceImpl@1f3940a
        String[org.eclipse.kura.configuration.ConfigurableComponent,org.eclipse.kura.data.DataService]
      		-> org.eclipse.kura.core.data.DataServiceImpl@6b0379
        String[org.osgi.service.event.EventAdmin]
      		-> org.eclipse.equinox.internal.event.EventComponent@7c4baf
        String[org.eclipse.kura.system.SystemService]
      		-> org.eclipse.kura.core.system.SystemServiceImpl@4cf97e
        String[org.eclipse.kura.net.NetworkService]
      		-> org.eclipse.kura.emulator.net.EmulatedNetworkServiceImpl@18fd5ea
```

Note that the component has two configurations. Also note the value of the ``kura.service.pid`` and ``DataService.target`` for the two configurations and note how a configuration is linked to the configuration of the DataService layer.

Inspect the ``org.eclipse.kura.data.DataService`` component:

```
osgi> comp 26
  ...
  Component configurations :
    Configuration properties:
      in-flight-messages.republish-on-new-session = true
      in-flight-messages.max-number = 9
      store.purge-age = 60
      store.capacity = 1000
      service.pid = org.eclipse.kura.data.DataService-1467897008976-2
      DataTransportService.target = (kura.service.pid=org.eclipse.kura.core.data.transport.mqtt.MqttDataTransport)
      objectClass = String[org.eclipse.kura.configuration.ConfigurableComponent,org.eclipse.kura.data.DataService]
      component.name = org.eclipse.kura.data.DataService
      store.housekeeper-interval = 900
      disconnect.quiesce-timeout = 10
      connect.retry-interval = 60
      service.factoryPid = org.eclipse.kura.data.DataService
      connect.auto-on-startup = true
      in-flight-messages.congestion-timeout = 0
      component.id = 26
      kura.service.pid = org.eclipse.kura.data.DataService
    Instances:
      org.eclipse.equinox.internal.ds.impl.ComponentInstanceImpl@1574f22
    	Bound References:
        String[org.eclipse.kura.db.DbService]
      		-> org.eclipse.kura.core.db.HsqlDbServiceImpl@1a62353
        String[org.eclipse.kura.status.CloudConnectionStatusService]
      		-> org.eclipse.kura.core.status.CloudConnectionStatusServiceImpl@19f19b4
        String[org.eclipse.kura.data.DataTransportService,org.eclipse.kura.ssl.SslServiceListener,org.eclipse.kura.configuration.ConfigurableComponent]
      		-> org.eclipse.kura.core.data.transport.mqtt.MqttDataTransport@d0af7a
    Configuration properties:
      in-flight-messages.republish-on-new-session = true
      in-flight-messages.max-number = 9
      store.purge-age = 60
      store.capacity = 10000
      service.pid = org.eclipse.kura.data.DataService-1467897089546-4
      DataTransportService.target = (kura.service.pid=org.eclipse.kura.core.data.transport.mqtt.MqttDataTransport-2)
      objectClass = String[org.eclipse.kura.configuration.ConfigurableComponent,org.eclipse.kura.data.DataService]
      component.name = org.eclipse.kura.data.DataService
      store.housekeeper-interval = 900
      disconnect.quiesce-timeout = 10
      connect.retry-interval = 60
      service.factoryPid = org.eclipse.kura.data.DataService
      connect.auto-on-startup = false
      in-flight-messages.congestion-timeout = 0
      component.id = 34
      kura.service.pid = org.eclipse.kura.data.DataService-2
    Instances:
      org.eclipse.equinox.internal.ds.impl.ComponentInstanceImpl@592f67
    	Bound References:
        String[org.eclipse.kura.data.DataTransportService,org.eclipse.kura.ssl.SslServiceListener,org.eclipse.kura.configuration.ConfigurableComponent]
      		-> org.eclipse.kura.core.data.transport.mqtt.MqttDataTransport@15198d0
        String[org.eclipse.kura.db.DbService]
      		-> org.eclipse.kura.core.db.HsqlDbServiceImpl@1a62353
        String[org.eclipse.kura.status.CloudConnectionStatusService]
      		-> org.eclipse.kura.core.status.CloudConnectionStatusServiceImpl@19f19b4
```


## Selecting a Connection at Build Time

Kura apps can select a specific CloudService by using a target filter in their component definition:

```
   <reference name="CloudService"
              policy="static"
              bind="setCloudService"
              unbind="unsetCloudService"
              cardinality="1..1" 
    	      interface="org.eclipse.kura.cloud.CloudService"
              target="(kura.service.pid=org.eclipse.kura.cloud.CloudService-2)"/>
```

Multiple CloudServiceS can be selected by specifying multiple references:

```
<reference name="CloudService"
           policy="static"
           bind="setCloudService"
           unbind="unsetCloudService"
           cardinality="1..1"
           interface="org.eclipse.kura.cloud.CloudService"
           target="(kura.service.pid=org.eclipse.kura.cloud.CloudService)"/>
     
<reference name="CloudService2"
           policy="static"
           bind="setCloudService2"
           unbind="unsetCloudService2"
           cardinality="1..1"
           interface="org.eclipse.kura.cloud.CloudService"
           target="(kura.service.pid=org.eclipse.kura.cloud.CloudService-2)"/>
```

## Selecting a Connection at Runtime
Kura ``ConfigurableComponent``S allow to configure the desired ``CloudService`` by specifying the Cloud Service reference target property in an attribute definition of its Meta Type.

Let's assume that the component definition of Configurable Component application **does not** specify a target filter for the Cloud Service:

```
<reference name="CloudService"
           policy="static"
           bind="setCloudService"
           unbind="unsetCloudService"
           cardinality="1..1"
           interface="org.eclipse.kura.cloud.CloudService"/>
```

Without the target filter the component will be satisfied by any one Cloud Service registered in the framework.
On the other hand hardcoding the target filter in the component definition can be not flexible for some applications.
In order to allow configuring the Cloud Service target, the cheapest solution is to just add the following attribute definition to the Configurable Component Meta Type:

```
        <AD id="CloudService.target"  
            name="CloudService.target"
            type="String"
            cardinality="0" 
            required="true"
            default="(kura.service.pid=org.eclipse.kura.cloud.CloudService)" 
            description="The pid (kura.service.pid) of the desired Cloud Service."/>

```

That's it.

The component will be satisfied by the the default Kura Cloud Service pid.

1. If the value of ``CloudService.target`` is modified, for example to **(kura.service.pid=org.eclipse.kura.cloud.CloudService-2)** the component instance will be **deactivated**, a new instance will be created and **activated**.
2. If any other configuration property is modified **and** the component has a **modified** method, the component will be updated, i.e. its **modified** method will be called.

For example, the Kura ``org.eclipse.kura.example.publisher`` project can be modified adding the above attribute definition to its Meta Type.

**WARNING** This approach has at least a downside: if the ``CloudService.target`` is modified specifying a pid that does not exist, the component instance will be deactivated and deregistered from the Kura Configuration Service.
This situation can currently only be recovered by a configuration rollback to the previous snapshot.

##Web UI Cloud Services

As of Kura 2.1.0, cloud connections can be created, deleted and configured from the **Cloud Services** view of the Kura Web UI.

![Cloud Services]( 	 https://s3.amazonaws.com/kura-resources/kura_wiki/cloud_services_2.png)

To appear in the **Cloud Services** view, a ``CloudServiceFactory`` provider will make use of some new properties.

A ``CloudService`` configuration created through the ``createConfiguration`` method of a ``CloudServiceFactory`` must have the following configuration property:

* **kura.cloud.service.factory.pid** this String property represent the relation between a CloudService configuration and its ``CloudServiceFactory``. It must match the value of the ``service.pid`` property of the ``CloudServiceFactory`` that has created the CloudService configuration.

TODO: link to ``DefaultCloudServiceFactory`` reference implementation for the KURA_2.1.0_RELEASE tag.

Specialized ``ConfigurableComponent``S or ``SelfConfiguringComponent``S not wanting to be displayed as generic **Services** in the Kura Web UI can set the following component property:
 
* **kura.ui.service.hide** if not set or set to **false** the configurations of the layers of the CloudServiceFactory will appear in the generic **Services** view of the Web UI like a regular ConfigurableComponent or SelfConfiguringComponent. Otherwise they will be hidden from this view.

TODO link to reference implementation.

The above properties can be seen inspecting the ``org.eclipse.kura.cloud.CloudService`` component from the OSGi console:

```
osgi> comp 8
	Component[
	name = org.eclipse.kura.cloud.CloudService
	...
	properties = {kura.ui.service.hide=true}
	...
]
Dynamic information :
  The component is satisfied
  All component references are satisfied
  Component configurations :
    Configuration properties:
      ...
      kura.cloud.service.factory.pid = org.eclipse.kura.core.cloud.factory.DefaultCloudServiceFactory
      ...
```

A ``CloudServiceFactory`` provider can set the following component properties:

* **kura.ui.csf.pid.default** this optional String property is used in the **Cloud Services** view as the default/example value of the **Cloud Service Pid** shown when a new connection is created.

* **kura.ui.csf.pid.regex** this optional String property is used as a validation regex for the value input in the **Cloud Service Pid** text box when a new connection is created in the **Cloud Services** view.

![Cloud Services New](https://s3.amazonaws.com/kura-resources/kura_wiki/cloud_services_new_2.png)

The above properties can be seen inspecting the ``org.eclipse.kura.core.cloud.factory.DefaultCloudServiceFactory`` component through the OSGi console:

```
osgi> comp 10
	Component[
	name = org.eclipse.kura.core.cloud.factory.DefaultCloudServiceFactory
	...
	properties = {service.pid=org.eclipse.kura.core.cloud.factory.DefaultCloudServiceFactory,
	              kura.ui.csf.pid.regex=org.eclipse.kura.cloud.CloudService\-[a-zA-Z0-9]+,
	              kura.ui.csf.pid.default=org.eclipse.kura.cloud.CloudService-2,
	              ...}
	...
]
```