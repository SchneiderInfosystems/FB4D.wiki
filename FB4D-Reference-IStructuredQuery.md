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