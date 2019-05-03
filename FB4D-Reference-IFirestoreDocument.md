## Interface _IFirestoreDocument_

The _Firestore_ database stores and retrieves documents with structured data. Documents can contain either a simple list of fields as well as complex nested objects organized in arrays and records (maps). Documents are organized in collections. In most cases a collection contains multiple identical structured documents comparable to records in a table of a relational database. However, a collection is more flexible and may contain differently structured documents.

In *FB4D*, the interface _IFirestoreDocument_ enables read access to documents retrieved from the _Firestore_ and write access to documents that will be written to the _Firestore database_.

### Write Access 

The constructor `TFirestoreDocument.Create` in the unit `FB4D.Document` allows to create an empty document that can be written later into the database by using the method `IFirestoreDatabase.InsertOrUpdateDocument` or `IFirestoreDatabase.PatchDocument`.

In order to add content into the document the method AddOrUpdateField allows to insert a new field or -- if the field exists already -- to overwrite it with new content. As field value a JSON value is expected. Because the _Firestore_ expects there field data with a declared data type a _Firestore_ specific JSON format is used here.
For this purpose the unit `FB4D.Helpers` contains a class helper for `TJSONObject` that offers several class functions to build all types of _Firestore_ fields. The following example shows how simple a string value can be generated that will be added to the field named `strField`: 

```
Doc.AddOrUpdateField('strField', TJSONObject.SetStringValue('This is is string'));
```
The following field types are supported in _Firestore_ and _FB4D_:

```
TFirestoreFieldType = (fftNull, fftBoolean, fftInteger, fftDouble,
 fftTimeStamp, fftString, fftBytes, fftReference, fftGeoPoint, fftArray,
 fftMap);
```

For this purpose the `TJSONHelper` class helper offers these functions:
```
class function SetStringValue(const Val: string): TJSONObject;
class function SetIntegerValue(Val: integer): TJSONObject;
class function SetBooleanValue(Val: boolean): TJSONObject;
class function SetDoubleValue(Val: double): TJSONObject;
class function SetTimeStampValue(Val: TDateTime): TJSONObject;
class function SetNullValue: TJSONObject;
class function SetReferenceValue(const ProjectID, Ref: string): TJSONObject;
class function SetGeoPointValue(Val: TLocationCoord2D): TJSONObject;
class function SetBytesValue(Val: TBytes): TJSONObject;
class function SetMapValue(MapVars: array of TJSONPair): TJSONObject;
class function SetArrayValue(ArrayVars: array of TJSONValue): TJSONPair;
```

In order to build nested data structures with maps and arrays the `TJSONHelper` class helper for `TJSONObject` offers for each field type a second class functions for build the entire JSON field value that includes the field name too. While in the first overload method `AddOrUpdateField` only the field body expects methods a second overload method expects the entire field in a `TJSONPair`. This second approach is also used to build nested structures for arrays and maps.
  
```
IFirestoreDocument = interface(IInterface)
  procedure AddOrUpdateField(const FieldName: string; Val: TJSONValue);
  procedure AddOrUpdateField(Field: TJSONPair); overload;
```
The first method expects in the second param `Val` the field body as TJSONObject (which is derived from TJSONValue). The second method expects the entire field as TJSONPair whereby the first part of this pair, the JSONString contains the field name while the second part, the JSONValue contains the field body with data type and value as JSONObject. 
```
class function SetStringValue(const Val: string): TJSONObject;
class function SetString(const VarName, Val: string): TJSONPair;
```

The following examples creates a map that contains a string field `MapStr` and an integer field `MapInt`:
```
IFirestoreDocument.AddOrUpdateField(TJSONObject.SetMap('MyMap', [
   TJSONObject.SetString('MapStr', 'Map would be called in Delphi "record"'),
   TJSONObject.SetInteger('MapInt', 324)]);
```