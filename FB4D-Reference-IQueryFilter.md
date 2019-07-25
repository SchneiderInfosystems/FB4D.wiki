### Interface _IQueryFilter_

This interface allows creating a filter query to build a structured query in order to retrieve data from the _Firestore Database_. The interface will be created by the following class functions for all supported field types. 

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

As where-operator, _Firestore_ supports only the following operators: _<, <=,>, >=, =, Array-Contains_

```
TWhereOperator = (woUnspecific, woLessThan, woLessThanOrEqual,
    woGreaterThan, woGreaterThanOrEqual, woEqual, woArrayContains);
```
You need nothing else than these class functions from the interface _IQueryFilter_. 

For further information see also [Google's Firestore Documentation: Query Operators](https://firebase.google.com/docs/firestore/query-data/queries#query_operators)