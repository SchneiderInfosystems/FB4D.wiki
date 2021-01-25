## Interface _IFirestoreDocuments_

This interface is used for a retrieve a collection of documents from the _Firestore_.

The interface offers the following functions:

```
IFirestoreDocuments = interface(IInterface)
  function Count: integer;
  function Document(Ind: integer): IFirestoreDocument;
  function ServerTimeStamp(TimeZone: TTimeZone): TDateTime;
  function SkippedResults: integer;
  function MorePagesToLoad: boolean;
  function PageToken: string;
  procedure AddPageTokenToNextQuery(Query: TQueryParams);
end;
```

While the first two functions allow access to the list of documents, the third function returns the timestamp as the document was read from the _Firestore_. This can be helpful in timestamp comparisons, where timestamps from the data must be compared to that of the read access, for example, to determine if a previous document write was done within the last minute or seconds. 

If the document list was fetched with the method _RunQuery_ by using an _offset_, the function SkippedResults returns the passed offset number to the query.

If _IFirestoreDatabase.Get_ was used to retrieve all documents in a collection, the _MorePagesToLoad_ function reports that not all documents fit into the returned page (set of documents). In this case, the _PageToken_ must be passed in the next _Get_ request, so that the next series of documents can be fetched. 
   