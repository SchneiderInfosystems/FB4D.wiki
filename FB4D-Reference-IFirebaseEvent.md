### Interface _IFirebaseEvent_

The method `IRealTimeDB.ListenForValueEvents`register an event handler and returns an `IFirebaseEvent`.

For stopping a running event handler the method `procedure IFirebaseEvent.StopListening(const NodeName: string = ''; MaxTimeOutInMS: cardinal = 500)` shall be called. 

**Attention:**
Unfortunately, the underlying _THTTPClient_ class does not support stopping an ongoing request unless new data is received. See also the pending change request 
[RSP-20827 in the Embarcadero's Quality Central](https://quality.embarcadero.com/browse/RSP-20827). 
To resolve this issue, _IFirebaseEvent_  must send a data change to the node where the event handler is listening. 
For this purpose, the current timestamp is written as an integer in the monitored JSON node. If the contents of this JSON node must be retained for further read access, this timestamp can also be written to a sub-node of the monitored node by specifying the _NodeName_ for the sub-node.
After writing this data change, the method waits for the stop of the handler. If the passed timeout (entered in milliseconds) has expired without that the handler thread was terminated, the thread is stopped hard, resulting in a memory leak.

The function `IFirebaseEvent.IsStopped: boolean` informs if the event listener is stopped or a stop is in progress.

The function `IFirebaseEvent.GetResourceParams: TRequestResourceParam` returns the path in the JSON tree of the listened node.