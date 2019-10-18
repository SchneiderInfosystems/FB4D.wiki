### Interface _IFirestoreDatabase_

This interface provides all functions for accessing the _Firestore Database_. The interface will be created by the constructor of the class _TFirestoreDatabase_ in the unit _FB4D.Firestore_. The constructor expects as parameters the **Project ID** of the _Firebase Project_ and the instance of the interface _IFirebaseAuthentication_ that is in the state _signed-in_. 
```
var
  Database: IFirestoreDatabase;
begin
  Database := TFirestoreDatabase.Create(<ProjectID: string>, <IFirebaseAuthentication>);
```
Alternatively, you can use the class factory _TFirebaseConfiguration.Database_ to get an instance of _IFirestoreDatabase_.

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

The method _InsertOrUpdateDocument_ allows storing a complete document with a set of fields. In case the document for the given _DocumentPath_ exists already this method overwrites the entire document.

```
function InsertOrUpdateDocumentSynchronous(
  DocumentPath: TRequestResourceParam; Document: IFirestoreDocument;
  QueryParams: TQueryParams = nil): IFirestoreDocument;
```

The method _PatchDocument_ allows updating only some fields of a document. For this purpuse, the parameter _UpdateMask_ contains the list of fields which shall be overwritten from the given _DocumentPart_. With empty _Mask_ parameter the method returns the entire updated document. If a list of fields is defined in the parameter _Mask_ just this fields will be packed into the document that will be returned.

```
function PatchDocumentSynchronous(DocumentPath: TRequestResourceParam;
  DocumentPart: IFirestoreDocument; UpdateMask: TStringDynArray;
  Mask: TStringDynArray = []): IFirestoreDocument;
```

The method _Delete_ allows deleting a distinct document in a collection.

```
function DeleteSynchronous(Params: TRequestResourceParam; 
  QueryParams: TQueryParams = nil): IFirebaseResponse;
```
The status in the response informs if the deletion was successfully done.

The method _IFirestoreDatabase.RunQuery_ allows retrieving data from the _Firestore_ by using a structured query which is comparable to an SQL query statement. As a parameter, an instance to a [structured query](FB4D-Reference-IStructuredQuery) is expected. It returns by [_IFirestoreDocuments_](FB4D-Reference-IFirestoreDocuments) a list of documents that contains usually just one document.

```
function RunQuerySynchronous(StructuredQuery: IStructuredQuery): 
  IFirestoreDocuments;
```

For queries on child collections there is an additional overloaded method available that takes a document path:
```
function TFirestoreDatabase.RunQuerySynchronous(
  DocumentPath: TRequestResourceParam;
  StructuredQuery: IStructuredQuery): IFirestoreDocuments; overload;
```
Be aware that the last (lowest) level of the document path must not be written in the _DocumentPath_ because this document name shall be passed in _IStructuredQuery.Collection_. 

## Transactions

Transaction support is still under construction. Please visit this page again in a few weeks.