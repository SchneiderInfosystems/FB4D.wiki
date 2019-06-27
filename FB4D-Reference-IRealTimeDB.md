### Interface _IRealTimeDB_

In this chapter, the synchronous method calls will be described only in order to simplify the description. 

The _Get_ method returns a JSON node with all sub-nodes for a distinct JSON path. For this purpose, the node path will be passed as a dynamic string array in the `ResourceParams` (e.g. ['Top', 'Mid', 'Low'] for a JSON path '/Top/Mid/Low'). As result, the caller gets a _TJSONValue_ class which can be a derived _TJSONObject_ for a JSON node that includes more than one field or contains sub-nodes. Be aware that the caller has to free this TJSONValue in order to avoid memory leaks.
  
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
