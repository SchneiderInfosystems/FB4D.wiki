# FB4D Interface Reference

This document describes all **FB4D** class interfaces locatable in the unit _FB4D.Interfaces_. To simplify the interface description the synchronous method call will be described only. The asynchronous method requires the same parameters together with two call back methods for success and failure situation. Keep in mind that for asynchronous calls the caller class must be alive as long the call is ongoing.

## Interfaces for Firebase Authentication

Before you can addressing any other _Firebase Service_ every application has to call the _Firebase Authentication Service_ in order to get an authentication token.
 
[Interface _IFirebaseAuthentication_](FB4D-Reference-IFirebaseAuthentication)

[Interface _IFirebaseUser_](FB4D-Reference-IFirebaseUser)

[Interface _ITokenJWT_](FB4D-Reference-ITokenJWT)

## Interfaces for Real Time Database 

_Rom was not built in one day. That is why this chapter and the followings are still under construction. Please visit this page in few days again._

### Interface _IRealTimeDB_

### Interface _IFirebaseEvent_

## Interfaces for Firestore Database

### Interface _IFirestoreDatabase_

This interface provides all functions for accessing the _Firestore Database_. The interface will be created by the constructor of the class _TFirebaseBase_ in the unit _FB4D.Firestore_. The constructor expects the **Project ID** of the _Firebase Project_ as parameter and an instance of the interface IFirebaseAuthentication that is in the state _signed-in_.

```
var
  Database: IFirestoreDatabase;
begin
  Database := TFirestoreDatabase.Create(<ProjectID: string>, <IFirebaseAuthentication>);
```

The method _Get_ retrieves one distinct document from a collection.
```
  function GetSynchronous(Params: TRequestResourceParam; 
    QueryParams: TDictionary<string, string> = nil): IFirestoreDocuments;
```
  The following examples shows how a document with given document ID can be retrieved by using the asynchronous _Get_ method:
 
```
Database.Get(['MyCollection', DocumentID: string], nil, OnDocuments, OnError); 
```

The method _CreateDocument_ allows to create an empty new document for a given document path.
```
function CreateDocumentSynchronous(DocumentPath: TRequestResourceParam;
  QueryParams: TDictionary<string, string> = nil): IFirestoreDocument
```

The method _InsertOrUpdateDocument_ allows to store a complete document with set of fields. In case the document for the given _DocumentPath_ exists already this method overwrites the entire document.

```
function InsertOrUpdateDocumentSynchronous(
  DocumentPath: TRequestResourceParam; Document: IFirestoreDocument;
  QueryParams: TQueryParams = nil): IFirestoreDocument;
```

The method _PatchDocument_ allows to update only some fields of a document. For this purpuse the parameter _UpdateMask_ contains the list of fields which shall be overwriten from the given _DocumentPart_. The method returns the entire updated document.

```
function PatchDocumentSynchronous(DocumentPath: TRequestResourceParam;
  DocumentPart: IFirestoreDocument; UpdateMask: TStringDynArray;
  Mask: TStringDynArray = []): IFirestoreDocument;
```

The method _Delete_ allows to delete a distinct document in a collection.

```
function DeleteSynchronous(Params: TRequestResourceParam; 
  QueryParams: TQueryParams = nil): IFirebaseResponse;
```
The status in the respose informs if the deletion was successfully done.

The method _IFirestoreDatabase.RunQuery_ allows to retrieve data from the _Firestore_ by using a structured query which is comparable to an SQL query statement. As parameter an instance to a [structured query](#interface-istructuredquery) is expected. It returns by [_IFirestoreDocuments_](#interface-_ifirestoredocuments) a list of documents that contains usually just one document.

```
function RunQuerySynchronous(StructuredQuery: IStructuredQuery): IFirestoreDocuments;
```

### Interface _IStructuredQuery_

This interface allows to create a query for retrieve data from the _Firestore Database_. The interface will be created by the class function ``TStructuredQuery.CreateForCollection`` in the unit _FB4D.Firestore_. 

This interface supports a fluent interface design. That is why the methods ``QueryForFieldFilter`` and ``QueryForCompositeFilter`` can be called in cascades because they returns the caller interface for adding a next query. 

The following sample illustrates how simple a query can build for retrieve all nodes of ``MyCollection`` that contains a sub node ``MyValue`` which fits to the content in the string variable ``SearchValue``.

```
var
  Database: IFirestoreDatabase;
begin
  Database.RunQuery(
    TStructuredQuery.CreateForCollection('MyCollection').QueryForFieldFilter(
      TQueryFilter.StringFieldFilter('MyAttribute', woEqual, SearchValue:string)),
    OnDocuments, OnRequestError);
```

The above query fits to the follwing demo data. For a ``SearchValue``  ``red`` the document with the ID _2MPuHwXjoMUuVeU9f34e_ will be returned:

![Firebase console shows demo data for example query ](https://github.com/SchneiderInfosystems/FB4D/wiki/FirestoreExampleCollection.png)

The method ``QueryForCompositeFilter`` allows to combine several _IQueryFilter_ by applying the logical _And_ operator.

The following example shows a simple composite query for the search term: ``(MyAttribute='red') and (MyVal <= 5.0)``

```
Database.RunQuery(
  TStructuredQuery.CreateForCollection('MyCollection').QueryForCompositeFilter(
    coAnd,
    [TQueryFilter.StringFieldFilter('MyAttribute', woEqual, 'red'),
     TQueryFilter.BooleanFieldFilter('MyVal', woLessThan, 5.0)]),
  OnDocuments, OnRequestError)
```
Because the Delphi class interface uses automatic reference counting _ARC_ you do not need manually to get free the created instances of _IQueryFilter_ and _IStructuredQuery_. This enables the high efficent fluent design.

### Interface _IQueryFilter_

This interface allows to create a filter query for build a structured query in order to retrieve data from the _Firestore Database_. The interface will be created by the following class functions for all supported field types. 

```
class function IntegerFieldFilter(const WhereFieldPath: string;
  WhereOperator: TWhereOperator; WhereValue: integer): IQueryFilter;

class function DoubleFieldFilter(const WhereFieldPath: string;
  WhereOperator: TWhereOperator; WhereValue: double): IQueryFilter;

class function StringFieldFilter(const WhereFieldPath: string;
  WhereOperator: TWhereOperator; const WhereValue: string): IQueryFilter;

class function BooleanFieldFilter(const WhereFieldPath: string;
  WhereOperator: TWhereOperator; WhereValue: boolean): IQueryFilter;

class function TimestampFieldFilter(const WhereFieldPath: string;
  WhereOperator: TWhereOperator; WhereValue: TDateTime): IQueryFilter; 
```
You need nothing else than these class functions from the interface _IQueryFilter_. 

### Interface _IFirestoreDocument_

### Interface _IFirestoreDocuments_

## Interface for Firebase Functions

### Interface _IFirebaseFunctions_ 

## Interface for Firebase Storage

### Interface _IFirebaseStorage_

### Interface _IStorageObject_

## Interfaces for access the Firebase REST API 

These two interfaces are ordinarily used internally in the library only. 

### Interface _IFirebaseRequest_

The class _TFirebaseRequest_ in the unit _FB4D.Request_ implements this class for send synchronous and asynchronous REST API requests to all _Firebase Services_.

The constructor for _TFirebaseRequest_ expects the base URI of the _Firebase Service_. The _RequestID_ is for asynchronous calls to identify the request within the callback functions. For synchronous calls the _RequestID_ is not required. Most _Firebase Service_ expects authentication. For this purpose the _IFirebaseAuthentication_ is used.
 
```
constructor TFirebaseRequest.Create(const BaseURI: string; 
  const RequestID: string = '';
  Auth: IFirebaseAuthentication = nil);
```
### Interface _IFirebaseResponse_

The class _TFirebaseResponse_ in the unit _FB4D.Response implements this class.  The function _TFirebaseRequest.SendRequestSynchronous_ returns this interface directly. In the asynchronous function _SendRequest_ this interface will be returned in the success callback function. 
