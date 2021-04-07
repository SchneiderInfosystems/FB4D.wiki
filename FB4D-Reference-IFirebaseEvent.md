### Interface _IFirebaseEvent_

The method `IRealTimeDB.ListenForValueEvents`register an event handler and returns an `IFirebaseEvent`.

For stopping a running event handler the method `procedure IFirebaseEvent.StopListening(MaxTimeOutInMS: cardinal = 500)` can be called. The method waits with the given timeout until the listener thread is terminated.

Hint:
Since [RSP-20827](https://quality.embarcadero.com/browse/RSP-20827) is solved, there is no longer a workaround required to stop the listener by writing a stop node. 

The function `IFirebaseEvent.GetLastReceivedMsg: TDateTime` returns the timestamp of the last message received from the _Firebase RT DB Service_.

The function `IFirebaseEvent.IsStopped: boolean` informs if the event listener is stopped or a stop is in progress.

The function `IFirebaseEvent.GetResourceParams: TRequestResourceParam` returns the path in the JSON tree of the listened node.