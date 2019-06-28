### Interface _IRealTimeDB_

This chapter mainly only describes the synchronous method calls for the convenience of description. The asynchronous method calls are identical but with additional callback routines for success and failure.

#### Read a JSON Node
 
The _Get_ method reads a JSON node and returns it with all subnodes for a given JSON path.
For this purpose, the node path is passed in the `ResourceParams` as a dynamic string array (e.g. ['Top', 'Mid', 'Low'] to build the following JSON path: '/Top/Mid/Low'). 

As a result, the caller receives a _TJSONValue_ class, which can be a derived _TJSONObject_ for a JSON node that contains more than one field or subnodes. Note that the caller has to free this _TJSONValue_ to avoid memory leaks. 

    function GetSynchronous(ResourceParams: TRequestResourceParam;
      QueryParams: TQueryParams = nil): TJSONValue; 

The _QueryParams_ can optionally be used to sort the result with Order-By or to limit the range of the result. 
The following code excerpt shows an application for using the asynchronous _Get_ method call along with the optional arguments in _QueryParams_.

    procedure TMyForm.GetRealTimeNodes(const TopNodeName, MidNodeName, 
      SortNodeName: string; NumberOfFirstRow, NumberOfLastRow: integer);
    var
      Query: TQueryParams;
    begin
      Query := TQueryParams.Create;
      try
        with Query do
        begin
          Add(cGetQueryParamOrderBy, ['"' + SortNodeName + '"']);
          Add(cGetQueryParamLimitToFirst, [NumberOfFirstRow]);
          Add(cGetQueryParamLimitToLast, [NumberOfLastRow]);
        end;
        fRealTimeDB.Get([TopNodeName, MidNodeName], OnGetResponse, OnGetError, Query);
      finally
        Query.Free;
      end; 
    end;

    procedure TMyForm.OnGetResponse(ResourceParams: TRequestResourceParam;
      Val: TJSONValue); ...

    procedure TMyForm.OnGetError(const RequestID, ErrMsg: string); ...
  
#### Write a JSON Node

The _Put_ method writes or overwrites an entire JSON node with all its child nodes for a given JSON path.

    function PutSynchronous(ResourceParams: TRequestResourceParam;
      Data: TJSONValue; QueryParams: TQueryParams = nil): TJSONValue; 

The following code excerpt shows an application for using the asynchronous _Put_ method call.

    procedure TMyForm.GetRealTimeNodes(const TopNodeName, MidNodeName, 
      FieldAVal, FieldBVal: string);
    var
      Data: TJSONObject;
    begin
      Data := TJSONObject.Create;
      try
        Data.AddPair('FieldA', FieldAVal);
        Data.AddPair('FieldB', FieldBVal);
        fRealTimeDB.Put([TopNodeName, MidNodeName], Data, OnPutResponse, OnPutError);
      finally
        Data.Free;
      end;
    end;
    
    procedure TMyForm.OnPutResp(ResourceParams: TRequestResourceParam;
      Val: TJSONValue); ...

    procedure TMyForm.OnPutError(const RequestID, ErrMsg: string); ...

#### Delete a JSON Node

To delete an entire node in the JSON tree you must use the _Delete_ method. In the _ResourceParams_ pass the desired JSON path as a dynamic string array.

    function DeleteSynchronous(ResourceParams: TRequestResourceParam;
      QueryParams: TQueryParams = nil): boolean;

#### The chapter is still under construction 

The following methods are not yet explained:

    function PostSynchronous(ResourceParams: TRequestResourceParam;
      Data: TJSONValue; QueryParams: TQueryParams = nil): TJSONValue; 

Note that the caller has to free this _TJSONValue_ to avoid memory leaks. 

    function PatchSynchronous(ResourceParams: TRequestResourceParam;
      Data: TJSONValue; QueryParams: TQueryParams = nil): TJSONValue; 

Note that the caller has to free this _TJSONValue_ to avoid memory leaks. 

    function ListenForValueEvents(ResourceParams: TRequestResourceParam;
      ListenEvent: TOnReceiveEvent; OnStopListening: TOnStopListenEvent;
      OnError: TOnRequestError;
      OnAuthRevoked: TOnAuthRevokedEvent = nil): IFirebaseEvent;

    function GetLastKeepAliveTimeStamp: TDateTime;

    function GetServerVariablesSynchronous(const ServerVarName: string;
      ResourceParams: TRequestResourceParam): TJSONValue;
