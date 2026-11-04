## Interface _IFirestoreDatabase_

This interface provides all functions for accessing the _Firestore Database_. 

### Create an instance for the interface _IFirestoreDatabase_

The interface will be created by the constructor of the class _TFirestoreDatabase_ in the unit _FB4D.Firestore_. The constructor expects as parameters the **Project ID** of the _Firebase Project_ and the instance of the interface _IFirebaseAuthentication_ that is in the state _signed-in_. 
If you use more than one database in the same project, you must also pass the **DatabaseID**.

```pascal
var
  Database: IFirestoreDatabase;
begin
  Database := TFirestoreDatabase.Create(const ProjectID: string; Auth: IFirebaseAuthentication; const DatabaseID: string = DefaultDatabaseID);
```

Alternatively, you can use the class factory _TFirebaseConfiguration.Database_ to get an instance of _IFirestoreDatabase_.

### Read one Document of a Collection by their Document Id

The method _Get_ retrieves one distinct document from a collection when the collection and the document ID are passed in the params array.
If the document was present in the Firestore collection, the function GetSynchronous returns a document list with one document. If no document was found in the Firestore, nil is returned.
```pascal
function GetSynchronous(Params: TRequestResourceParam; 
  QueryParams: TDictionary<string, string> = nil): IFirestoreDocuments;
```
  The following examples show, how a document with a given document ID can be retrieved by using the asynchronous _Get_ method:
 
```pascal
Database.Get(['MyCollection', DocumentID: string], nil, OnDocuments, OnError); 

procedure OnDocuments(const Info: string; Documents: IFirestoreDocuments);
var
  Doc: IFirestoreDocument;
begin
  if assigned(Documents) and (Documents.Count = 1) then
  begin
    Doc := Documents.Document(0);
  end;
end;

procedure OnError(const RequestID, ErrMsg: string);
begin
  ShowMessage(ErrMsg);
end;
```

### Read all Documents of a Collection

The _Get_ method can also be used to retrieve all documents from a collection. For this purpose, only the collection name shall be passed within the params array. For collections with more than 20 documents (default page size), the _Get_ method shall be called several times until `IFirestoreDocuments.MorePagesToLoad` is no longer true. Thereby, in the 2nd parameter `TQueryParams` the last `PageToken` must be passed.

```pascal
var 
  DocsFromLastGet: IFirestoreDocuments; 
begin
  Query := TQueryParams.CreateQueryParams.AddPageSize(10);
  if DocsFromLastGet.MorePagesToLoad then
    Query.AddPageToken(DocsFromLastGet.PageToken);
  Database.Get(['MyCollection'], Query, OnDocuments, OnError); 
end;
```

### Create a new Document

The method _CreateDocument_ allows you to create an empty new document for a given document path.
```pascal
function CreateDocumentSynchronous(DocumentPath: TRequestResourceParam;
  QueryParams: TQueryParams = nil): IFirestoreDocument
```

### Insert or Update all Fields of a Document

The method _InsertOrUpdateDocument_ allows storing a complete document with a set of fields. In case the document for the given _Document.DocumentPath_ exists already this method overwrites the entire document.

```pascal
function InsertOrUpdateDocumentSynchronous(Document: IFirestoreDocument;
  QueryParams: TQueryParams = nil): IFirestoreDocument;
```

If you want to save a loaded and existing document to a different path, the following overloaded method with the additional parameter _DocumentPath_ is useful.  

```pascal
procedure InsertOrUpdateDocumentSynchronous(DocumentPath: TRequestResourceParam;
  Document: IFirestoreDocument; QueryParams: TQueryParams;
  OnDocument: TOnDocument; OnRequestError: TOnRequestError); overload;
```

### Update parts of a Document

The method _PatchDocument_ allows updating only some fields of a document. For this purpose, the parameter _UpdateMask_ contains the list of fields which shall be overwritten from the given _DocumentPart_. With the empty _Mask_ parameter, the method returns the entire updated document. If a list of fields is defined in the parameter _Mask_ just these fields will be packed into the document that will be returned.

```pascal
function PatchDocumentSynchronous(DocumentPart: IFirestoreDocument; 
  UpdateMask: TStringDynArray; Mask: TStringDynArray = []): IFirestoreDocument;
```
If you want to patch a loaded and existing document to a different path, the following overloaded method with the additional parameter _DocumentPath_ is useful.  

```pascal
function PatchDocumentSynchronous(DocumentPath: TRequestResourceParam;
  DocumentPart: IFirestoreDocument; UpdateMask: TStringDynArray;
  Mask: TStringDynArray = []): IFirestoreDocument; overload;
```

### Delete a Document in a Collection

The method _Delete_ allows deleting a distinct document in a collection.

```pascal
function DeleteSynchronous(Params: TRequestResourceParam): IFirebaseResponse;
```
The status in the response informs if the deletion was successfully done.

> [!NOTE]
> The deprecated version of this method has an additional optional parameter `QuerParams` which had no functional purpose. The previous method is marked as deprecated and will be removed with version 1.3.

### Search for Documents in a Collection by using a Filter Criteria for Fields

The method _IFirestoreDatabase.RunQuery_ allows retrieving data from the _Firestore_ by using a structured query that is comparable to an SQL query statement. As a parameter, an instance to a [structured query](FB4D-Reference-IStructuredQuery) is expected. It returns by [_IFirestoreDocuments_](FB4D-Reference-IFirestoreDocuments) a list of documents that contains usually just one document.

```pascal
function RunQuerySynchronous(StructuredQuery: IStructuredQuery): 
  IFirestoreDocuments;
```

For queries on child collections there is an additional overloaded method available that takes a document path:
```pascal
function TFirestoreDatabase.RunQuerySynchronous(
  DocumentPath: TRequestResourceParam;
  StructuredQuery: IStructuredQuery): IFirestoreDocuments; overload;
```
Be aware that the last (lowest) level of the document path must not be written in the _DocumentPath_ because this document name shall be passed in _IStructuredQuery.Collection_. 

### Database Aggregation Queries
_Supported since FB4D v1.9.2_

Firestore provides the ability to run server-side aggregation queries like `COUNT()`, `SUM()`, and `AVG()` directly on the server without having to transfer the documents to the client. This is especially useful for performing calculations efficiently over large collections.

FB4D supports both synchronous and asynchronous aggregation queries:
```pascal
/// Runs an asynchronous aggregation query (result via callback TOnAggregationResult)
procedure RunAggregationQuery(StructuredQuery: IStructuredQuery; const Aggregations: array of TAggregationField; OnResult: TOnAggregationResult; OnRequestError: TOnRequestError);

/// Runs a synchronous aggregation query and returns an IAggregationResult
function RunAggregationQuerySynchronous(StructuredQuery: IStructuredQuery; const Aggregations: array of TAggregationField): IAggregationResult;
```
#### Defining the Aggregations (`TAggregationField`)
You define one or more aggregations using the `TAggregationField` record. You can use its class factory functions:
* `TAggregationField.Count(const Alias: string = ''; CountUpTo: Int64 = 0)`
* `TAggregationField.Sum(const FieldPath: string; const Alias: string = '')`
* `TAggregationField.Avg(const FieldPath: string; const Alias: string = '')`

**Firestore limitations:** A single request may contain up to 5 aggregations.

> [!WARNING]
> `Sum` and `Avg` are evaluated using the index of the specified field. Documents that do not contain this field are completely excluded from the entire aggregation query (even affecting `Count` in the same request).
> 
> **Example with 4 documents:** `Doc1 (price: 10)`, `Doc2 (price: 20)`, `Doc3 (price: 30)`, `Doc4 (no price field)`
> * `Count` alone returns **4**.
> * `Count` combined with `Sum('price')` and `Avg('price')` only evaluates `Doc1`â€“`Doc3` and returns `Count` = **3**, `Sum` = **60**, `Avg` = **20**.

> [!WARNING]
> `Sum` and `Avg` are evaluated using the index of the specified field. Documents that do not contain this field are completely excluded from the entire aggregation query (even affecting `Count` in the same request).
> 
> **Example with 4 documents:** `Doc1 (price: 10)`, `Doc2 (price: 20)`, `Doc3 (price: 30)`, `Doc4 (no price field)`
> * `Count` alone returns **4**.
> * `Count` combined with `Sum('price')` and `Avg('price')` only evaluates `Doc1`–`Doc3` and returns `Count` = **3**, `Sum` = **60**, `Avg` = **20**.

#### Querying the Result (`IAggregationResult`)

The `IAggregationResult` interface provides typed access to the result values returned by Firebase, addressed by their alias name.

```pascal
IAggregationResult = interface
  function GetCount(const Alias: string = 'field_1'): Int64;
  function GetDouble(const Alias: string): double;
  function GetInt64(const Alias: string): Int64;
  function HasField(const Alias: string): boolean;
  function ReadTime: TDateTime;
  function AliasNames: TArray<string>;
end;
```
> [!TIP]
> If you omitted the `Alias` string when defining your aggregation, Firestore automatically assigns consecutive aliases like `field_1`, `field_2`, etc.

#### Example: Running a COUNT and SUM
```pascal
var
  Query: IStructuredQuery;
  AggResult: IAggregationResult;
begin
  Query := TStructuredQuery.CreateForCollection('invoices');
  
  AggResult := myFirestoreDb.RunAggregationQuerySynchronous(Query, [
    TAggregationField.Count('total_invoices'),
    TAggregationField.Sum('price', 'sum_price')
  ]);

  if Assigned(AggResult) then
  begin
    Writeln('Total count: ', AggResult.GetCount('total_invoices'));
    Writeln('Total sum: ', AggResult.GetDouble('sum_price'):0:2);
  end;
end;
```

### Database Batch Get Queries
_Supported since FB4D v1.9.2_

Firestore provides the ability to retrieve multiple documents from the database in a single request using the `batchGet` API. This is significantly faster and more efficient than making multiple separate `GET` requests, especially when requesting a known set of documents.

FB4D supports both synchronous and asynchronous `batchGet` requests:
```pascal
/// Retrieves multiple documents in a single request asynchronously.
procedure BatchGet(const DocumentPaths: TRequestResourceParams; OnDocuments: TOnDocuments; OnRequestError: TOnRequestError); overload;

/// Retrieves multiple documents in a single request synchronously.
function BatchGetSynchronous(const DocumentPaths: TRequestResourceParams): IFirestoreDocuments; overload;
```
> [!NOTE]
> `BatchGet` and `BatchGetSynchronous` are accessible via `IFirestoreDatabase`. 

#### Defining the Document Paths (`TRequestResourceParams`)
Both functions accept an array of document paths, defined via the `TRequestResourceParams` type (which resolves to `array of TRequestResourceParam`).
A single `TRequestResourceParam` is simply an array of strings representing the path to a document collections and its ID, for instance: `['users', 'user1']`.

Therefore, the `DocumentPaths` array expects a format like `[['collection1', 'doc1'], ['collection2', 'doc2']]`. FB4D internally resolves these paths to their fully qualified Firestore resource names.

#### Example: Fetching Two Documents using BatchGet
```pascal
var
  DocPaths: TRequestResourceParams;
  Docs: IFirestoreDocuments;
  i: Integer;
begin
  SetLength(DocPaths, 2);
  DocPaths[0] := ['users', 'user1'];
  DocPaths[1] := ['config', 'settings'];
  
  // Synchronously fetch both documents
  Docs := myFirestoreDb.BatchGetSynchronous(DocPaths);

  if Assigned(Docs) then
  begin
    Writeln('Retrieved ', Docs.Count, ' documents.');
    for i := 0 to Docs.Count - 1 do
      Writeln('Found document: ', Docs.Document(i).DocumentName(False));
  end;
end;
```
> [!TIP]
> If a requested document does not exist, Firestore will omit it from the found documents list. Therefore, `Docs.Count` might be less than `Length(DocPaths)` if some documents are missing. FB4D safely ignores the missing ones and only parses the documents that map to the `found` node in the payload.

### Firestore listener

In order to be able to react to changes in the Firestore, a listener has been introduced for the following monitoring functions:
- Monitoring of a single document
- Monitoring of a whole collection: 
  - A new document has been added
  - A document has been changed
  - A document has been deleted
- Monitoring a collection with a filter criterion

The listener can monitor several documents and collections at the same time. To do this, the monitoring must first be registered with Subscribe before the listener can be started.

The following function monitors a single document. In case of changes in the document, the `OnChanchedDoc` call back method will be called and returns the entire document. In case the observed document was deleted, the `OnDeletedDoc` call back method will be started. You can subscribe to more than one document by a repeated call of `SubscribeDocument`. The function returns the target ID for this subscription. 

```pascal
function SubscribeDocument(DocumentPath: TRequestResourceParam;
  OnChangedDoc: TOnChangedDocument;
  OnDeletedDoc: TOnDeletedDocument): cardinal;

type
  TOnChangedDocument = procedure(ChangedDocument: IFirestoreDocument) of object;
  TOnDeletedDocument = procedure(const DeleteDocumentPath: string;
    TimeStamp: TDateTime) of object;
```

To be able to monitor all documents in a collection, use `SubscribeQuery`. Thereby you can use the filter options to restrict the resulting set of documents by using a query. The sort ordering of the resulting document set is also possible. For each changed or newly created document you get a call of the call back method `OnChangedDoc`. 

```pascal
function SubscribeQuery(Query: IStructuredQuery;
  OnChangedDoc: TOnChangedDocument; OnDeletedDoc: TOnDeletedDocument;
  DocumentPath: TRequestResourceParam = []): cardinal;
```

If all documents of a subcollection should be monitored, the path to the subcollection without the subcollection's own name can be specified with the optional parameter `DocumentenPath`. Unfortunately, the Firestore does not support monitoring changes in nested collections. In this case `IncludesDescendants` must be set to false.

The following example shows how to monitor all documents in the users/christoph/bookings/* subcollection:

```pascal
fDatabase.SubscribeQuery(TStructuredQuery.CreateForCollection('bookings'),
  OnFSChangedDocInCollection, OnFSDeletedDocCollection, ['users', 'christoph']);
```
After stopping the listener, you can change your subscription by removing previous targets with `Unscubscribe` and adding new ones.

```pascal
procedure Unsubscribe(TargetID: cardinal);
```

Finally, you can start the Firestore listener. Thereby giving a method that will be called when the listener stops again. Additionally, you register an event handler for the error case. Optionally, you can be informed when the authorization tokens need to be renewed. If the connection to the _Firestore Server_ will be interrupted, the listener will automatically re-establish the connection as soon as the server is available again. To let the application know if the _Firestore Server Connection_ is active, a callback method for OnConnectionStateChange can be registered. In case the optional flag _DoNotSynchronizeEvents_ is set, the listener calls all callback methods including _OnChangedDoc_ and _OnDeletedDoc from the background thread. This can be useful within a service application or if no GUI update shall be done within the callback methods.

```pascal
procedure StartListener(OnStopListening: TOnStopListenEvent;
  OnError: TOnRequestError; OnAuthRevoked: TOnAuthRevokedEvent = nil;
  OnConnectionStateChange: TOnConnectionStateChange = nil;
  DoNotSynchronizeEvents: boolean = false);

type
  TOnStopListenEvent = procedure(Sender: TObject) of object;
  TOnRequestError = procedure(const RequestID, ErrMsg: string) of object;
  TOnAuthRevokedEvent = procedure(TokenRenewPassed: boolean) of object;
  TOnConnectionStateChange = procedure(ListenerConnected: boolean) of object;
```
If you are no longer interested in change notification for the subscriptions or the monitoring targets need to be changed, call `StopListener`.

```pascal
procedure StopListener(RemoveAllSubscription: boolean = true);
```
In case of a connection interruption to the _Firestore Server_, you would like to know when the last message from the server arrived? The following function returns this local PC time. The last message can be from the listener or from the last Firestore request.

```pascal
function GetTimeStampOfLastAccess: TDateTime;
```
There are situations in `OnChangedDoc` and `OnDeletedDoc` of the listener in which it is important to know whether other document changes have already been received and will be processed next. In this situation, for example, a GUI update can be postponed, which makes the application faster and can eliminate annoying flickering. For this purpose, the method `CheckListenerHasUnprocessedDocument` or the `property ListenerHasUnprocessedDocuments: boolean` was introduced, which informs about pending documents. 

### Note about the exception while stopping the listener
 
When running the application in the Delphi IDE, you will see this silent exception of the class `ENetHTTPResponseException` with message 'Error reading data: (12017) The operation has been canceled'. This is not a defect, because it is a silent exception that the user will never see.

### Read Transactions

To read multiple documents from the same or even different collections at the same time, you can use a Read transaction. For example, use the following methods to read both documents _MyCollection/MyDocId1_ and _MyCollection2/MyDocId2_ from the same timestamp:

```pascal
var Transaction: TFirestoreReadTransaction;

Transaction := IFirestoreDatabase.BeginReadTransaction;

Query := TQueryParams.CreateQueryParams.AddTransaction(Transaction);
fDatabase.Get(['MyCollection', 'MyDocId'], Query, OnFirestoreGet, OnFirestoreError)
fDatabase.Get(['MyCollection2', 'MyDocId2'], Query, OnFirestoreGet, OnFirestoreError)
```

### Write Transactions

To start a write transaction, the `BeginWriteTransaction` method is called, which returns an interface to create, modify or extend documents. 

```pascal
function BeginWriteTransaction: IFirestoreWriteTransaction;

type
  IFirestoreWriteTransaction = interface
    function NumberOfTransactions: cardinal;
    procedure SetDoc(Document: IFirestoreDocument);
    procedure CreateDoc(Document: IFirestoreDocument);
    procedure UpdateDoc(Document: IFirestoreDocument);
    procedure PatchDoc(Document: IFirestoreDocument;
      UpdateMask: TStringDynArray);
   procedure TransformDoc(const FullDocumentName: string;
      Transform: IFirestoreDocTransform);
    procedure DeleteDoc(const DocumentFullPath: string);
  end;
```

The `NumberOfTransactions` method returns the number of UpdateDoc, PatchDoc or DeleteDoc calls. 

The `SetDoc` method prepares to write a document to the database. It will create a new document if it does not already exist, or completely overwrite all fields if it does. No preconditions are checked.

The `CreateDoc` method prepares to create a strictly new document in the database. Unlike `SetDoc`, this operation includes a precondition ensuring the document does not already exist. If the document already exists, the entire batch write will fail.

The `UpdateDoc` method prepares to update an existing document in the database. Unlike `SetDoc`, this operation includes a precondition ensuring the document must already exist. If the document does not exist, the entire batch write will fail.

The `PatchDoc` method prepares the modification of an existing document by adding or changing existing fields. 

The `DeleteDoc` method prepares to delete an existing document. 

The `TransformDoc` method offers to update a document by using the following server side calculations.
```pascal
  IFirestoreDocTransform = interface
    function SetServerTime(const FieldName: string): IFirestoreDocTransform;
    function Increment(const FieldName: string;
      Value: TJSONObject): IFirestoreDocTransform;
    function Maximum(const FieldName: string;
      Value: TJSONObject): IFirestoreDocTransform;
    function Minimum(const FieldName: string;
      Value: TJSONObject): IFirestoreDocTransform;
  end;
```
* `SetServerTime` set the server time of the commited write transaction into a timestamp field.
* `Increment` allows you to increment an integer or double field with a given increment value.
* `Maximum` calculates the maximal value of the field content and a given value and stores the result into an integer or a double field.
* `Minimum` calculates the minimum value of the field content and a given value and stores the result into an integer or a double field.

However, the documents in the database are not changed until a commit write transaction is executed, which executes all cumulated changes from the `IFirestoreWriteTransaction`. 

```pascal
  function CommitWriteTransactionSynchronous(
    Transaction: IFirestoreWriteTransaction): IFirestoreCommitTransaction;

  IFirestoreCommitTransaction = interface
    function CommitTime(TimeZone: TTimeZone = tzUTC): TDateTime;
    function NoUpdates: cardinal;
    function UpdateTime(Index: cardinal; TimeZone: TTimeZone = tzUTC): TDateTime;
  end;
```
If all changes could be written into the database with Commit, the method `CommitWriteTransaction` returns all timestamps of the updates and the whole Commit action.  
