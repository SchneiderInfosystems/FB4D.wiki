### Interface _IRealTimeDB_

This chapter only describes the synchronous method calls for convenience of description. The asynchronous method calls are identical but with additional callback routines for success and failure.

The _Get_ method returns a JSON node with all sub-nodes for a distinct JSON path. 
For this purpose, the node path in the `ResourceParams` is passed as a dynamic string array (e.g. ['Top', 'Mid', 'Low'] for a JSON path '/Top/Mid/Low'). 

As a result, the caller receives a _TJSONValue_ class, which can be a derived _TJSONObject_ for a JSON node that contains more than one field or subnodes. Note that the caller has to free this _TJSONValue_ to avoid memory leaks. The _QueryParams_ can optionally be used to order the result or the limit the range of the result. For details see the demo application in `TfmxFirebaseDemo.GetOptions`.
  
    function GetSynchronous(ResourceParams: TRequestResourceParam;
      QueryParams: TQueryParams = nil): TJSONValue; 

The _Put_ method writes or overwrites a JSON node with child nodes for a distinct JSON path.

    function PutSynchronous(ResourceParams: TRequestResourceParam;
      Data: TJSONValue; QueryParams: TQueryParams = nil): TJSONValue; 

The chapter is still under construction.

    function PostSynchronous(ResourceParams: TRequestResourceParam;
      Data: TJSONValue; QueryParams: TQueryParams = nil): TJSONValue; // The caller has to free the TJSONValue

    function PatchSynchronous(ResourceParams: TRequestResourceParam;
      Data: TJSONValue; QueryParams: TQueryParams = nil): TJSONValue; // The caller has to free the TJSONValue

    function DeleteSynchronous(ResourceParams: TRequestResourceParam;
      QueryParams: TQueryParams = nil): boolean;

    function ListenForValueEvents(ResourceParams: TRequestResourceParam;
      ListenEvent: TOnReceiveEvent; OnStopListening: TOnStopListenEvent;
      OnError: TOnRequestError;
      OnAuthRevoked: TOnAuthRevokedEvent = nil): IFirebaseEvent;

    function GetLastKeepAliveTimeStamp: TDateTime;

    function GetServerVariablesSynchronous(const ServerVarName: string;
      ResourceParams: TRequestResourceParam): TJSONValue;
