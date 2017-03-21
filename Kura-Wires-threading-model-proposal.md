# Kura Wires threading model proposal

This document proposes a threading model for Kura Wires, basic knowledge of this framework will be assumed.

In the first section of this document a subset of the possible wire graphs will be described, in particular it will be assumed that every component of graph belongs to one of the following three classes:

  * **Pure emitter**: This component implements the  `WireEmitter` interface only and can call `WireSupport.emit()` on the stack of an arbitrary thread, let's call this thread the *emitter thread*.

    More generally an *emitter thread* is a thread that dispatches envelopes across wire components, calling their `WireReceiver.onWireRecive()` method. Kura Wires does not implement global dedicated emitter threads: any thread that calls `WireSupport.emit()` becomes an emitter thread and delivers the envelopes itself.

    The `Timer` and `Subscriber` components belong to this class. For the first component the emitter thread is a thread from the global Quartz scheduler pool shared by all the `Timer` instances, for the latter one the emitter thread is a thread managed by the CloudService.

  * **Synchronous emitter**: This component implements both the `WireEmitter` and `WireReceiver` interfaces and does not introduce new emitter threads. This component is allowed to call `WireSupport.emit()` for emitting a Wire Envelope e<sub>1</sub> only inside a `WireReceiver.onWireRecive()` call, triggered by the reception of another `WireEnvelope` e<sub>2</sub>.

    If an envelope e<sub>2</sub> is emitted inside a call to `WireReceiver.onWireRecive()` triggered by the recepiton of another envelope e<sub>1</sub> we say that e<sub>1</sub> and e<sub>2</sub> are *associated*. The *association* relationship is transitive: if e<sub>0</Sub>, e<sub>1</sub> and e<sub>2</sub> are three wire envelopes, if e<sub>0</sub> is associated with e<sub>1</sub>, and e<sub>1</sub> is associated with e<sub>2</sub> then e<sub>0</sub> is associated with e<sub>2</sub>

    The `Asset` and `DB Filter` components belong to this class.

  * **Pure receiver**: This component implements `WireReceiver` only.

    The `Logger` component belongs to this class.

Assuming that all components in a graph belong to one of the classes above, if a pure emitter emits an envelope e<sub>0</sub> using an emitter thread t<sub>0</sub>, the delivery of e<sub>0</sub> and all of its associated envelopes will be performed **synchronously** by t<sub>0</sub>.

In this case the order of delivery of a set of associated envelopes in a subgraph rooted on a pure emitter is guaranteed to be performed in one of the following two ways:

 *  **Depth First**: Every time an envelope e<sub>0</sub> is emitted by a wire component C<sub>0</sub> that has an ordered set of children C<sub>1</sub>,...,C<sub>k</sub>, e<sub>0</sub> will not be delievered  to C<sub>i</sub> **until** e<sub>0</sub> and all its associated envelopes are delievered to C<sub>1</sub>, C<sub>2</sub>, ...,  C<sub>i-1</sub> **and** to all components in the subgraphs rooted on C<sub>1</sub>, C<sub>2</sub>, ...,  C<sub>i-1</sub> in the same way.

    Example:

    ![Depth First](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/wires-threading-model/depth-first.png)

 *  **Breadth First**: Every time an envelope e<sub>0</sub> is emitted by a wire component C<sub>0</sub> that has an ordered set of children C<sub>1</sub>,...,C<sub>k</sub>, e<sub>0</sub> will be delivered in order to C<sub>1</sub>,...,C<sub>k</sub> **and then** to all components in the subgraphs rooted on C<sub>1</sub>,...,C<sub>k</sub> in the same way.

    Example:

    ![Breadth First](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/wires-threading-model/breadth-first.png)

The user can choose between one of these delivery modes using a configuation parameter.

If all components of the graph belong to one of the classes introduced above the delivery of a set of associated envelopes is performed synchronously by an emitter thread, either depth first or breadth first. Wire graphs containing more than one pure emitter are also allowed, and it is also permitted to a wire component to be reachable from more than one of these components.

This implies that `WireReceiver.onWireRecive()` can be called concurrently from more than one emitter thread. This can lead to race conditions if the component is not thread safe.

This issue is solved by the framework by defining the `WireSupport.updated()` method as synchronized. This method is responsible for calling the `WireReceiver.onWireRecive()` method of any wire component.
This ensures that the calls to this method are properly serialized, making the wire components thread safe.

The wire graphs belonging to the subset described above are quite simple to design, and might be suitable for most basic applications. This class of wire graphs might however be affected by the following issue:

*  If a receiver component takes too long to return or never returns from its `WireReceiver.onWireRecive()` method, it will block the emitter thread, causing delays in the delivery of the envelopes to the other components of the same subgraph.
This can happen for example if a component performs blocking I/O or time consuming computations inside the `WireReceiver.onWireRecive()` method.

This issue is addressed introducing components that do not belong to any of the component classes defined before, it is therefore not solved by the framework itself but it is delegated to the designer of the wire graph to diagnose and solve it as described below.

## FIFO component

In this section the assumptions regarding the component classes will be dropped and general wire graphs will be considered.

For some applications issue descibed above is not acceptable, because almost deterministic behaviour could be required for a particular emitter thread. In this case delays and unpredictable response times introduced in this thread by "slow" components are not acceptable.

The FIFO component is introduced to solve this issue, it allows to introduce parallelism and decouple different portions of a subgraph, containing the nondeterminisc behaviour caused by some components inside specific emitter threads.

The FIFO component implements both the `WireEmitter` and `WireReceiver` interfaces, it behaves as follows:

* When the `WireReceiver.onWireRecive()` method is called, the received envelope is enqueued on a FIFO queue and the method returns immediately.

* A pool composed of a configurable number of threads pops the envelopes from the FIFO queue and delivers them to their recipients asynchronously.

The FIFO component is **not** a synchronous emitter because it will deliver the received envelopes using a thread pool managed by itself and not using the emitter threads that call its `WireReceiver.onWireRecive()`, it introduces **new** emitter threads.

If a FIFO component whose thread pool is composed by more than one thread emits a wire envelope e<sub>0</sub>:

* It is no longer guaranteed that the delivery of the envelopes associated with e<sub>0</sub> is strictly depth first or breadth first.

* The delivery of all the envelopes associated with e<sub>0</sub> might not be performed by the same emitter thread.

The FIFO queue has a configurable fixed length, if the components attached to a FIFO components are not fast enough the queue can become full, if this happens the user can choose between one of the following behaviours:

* **Discard envelopes**: If the queue is full and a new wire envelope is received, the new envelope will be dropped.

* **Block emitter thread**: If the queue is full and a new wire envelope is enqueued by an emitter thread, the latter will be blocked until the new envelope can be successfully added to the queue.

Some use cases for this component will now be illustrated:

#### Decoupling blocking wire components from an almost deterministic subgraph

![Decoupling](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/wires-threading-model/decoupling.png)

In the scenario above almost deterministic behaviour is required for *Det 1*, *Det 2* and *Timer*: the response times of *Timer*, *Det 1* and *Det 2* are predictable, and it is required that *Det 1* and *Det 2* reliably receive an envelope every n seconds.

The *Slow* and *Publisher* components perform potentially blocking operations introducing unpredictable resopnse times.

Introducing the FIFO component above and configuring in discard envelopes mode, it is possible to comply with the requirement above: the emitter thread of the *Timer* will not be affected by the the blocking components because it will not deliver envelopes to them, and so it cannot block inside their `WireReceiver.onWireRecive()` method.

#### Introducing controlled parallelism

![Parallel](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/wires-threading-model/parallel.png)

In the graph above the *Parallel1*, *Parallel2*, *Parallel3* components perform long running computations that can be safely performed in parallel.

This can be achieved introducing the *FIFO* component and configuring it to use a pool of more than one emitter thread. This allows to obtain a speedup in the "execution" of the whole graph if the device CPU is multi-processor or multi-core.

Since *Store* is a component that performs potentially blocking operations the *FIFO2* component it is introduced to decouple the emitter threads that drive the parallel components from it.

FIFO components that use a single emitter thread can also be used to reintroduce synchronous single-threaded envelope delivery after a parallel portion of a graph. For example in this case if *FIFO2* is configured to use a single emitter thread the portion of the graph at its right will be served synchronously by a single thread.
