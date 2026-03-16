### Interface _IQueryFilter_

This interface allows creating a filter query to build a structured query in order to retrieve data from the _Firestore Database_. The interface will be created by the following class functions for all supported field types. 

```pascal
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

As where-operator, _Firestore_ supports only the following operators: _<, <=,>, >=, =, <>, Array-Contains, ArrayContainsAny, InArray, NotInArray_

```pascal
TWhereOperator = (woUnspecific, woLessThan, woLessThanOrEqual,
    woGreaterThan, woGreaterThanOrEqual, woEqual, woNotEqual, 
    woArrayContains, woInArray, woArrayContainsAny, woNotInArray);
```
Be aware that the NotEqual operator currently can apply only on one field only. 
For using the _Array-Contains_ operator see also this blog 
[Firebase Blog: Better Arrays in Firestore](https://firebase.googleblog.com/2018/08/better-arrays-in-cloud-firestore.html)

You need nothing else than listed class functions from the interface _IQueryFilter_. 

For further information about queries see also [Google's Firestore Documentation: Query Operators](https://firebase.google.com/docs/firestore/query-data/queries#query_operators)