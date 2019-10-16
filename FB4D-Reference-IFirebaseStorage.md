### Interface _IFirebaseStorage_

This interface provides all functions for accessing the _Firestore Cloud Storage_. The interface will be created by the constructor of the class _TFirebaseStorage_ in the unit _FB4D.Storage_. The constructor expects as a parameter the **Bucket Name** of the _Firebase Project_ and an instance of the interface _IFirebaseAuthentication_ that is in the state _signed-in_. You will find the bucket name in the _Firebase Console_ in the storage tab. The bucket name is the storage address `gs://<your bucket name>` thereby you must remove the prefix `gs://`.
 
```
var
  Storage: IFirebaseStorage;
begin
  Storage := TFirebaseStorage.Create(<BucketName: string>, <IFirebaseAuthentication>);
```
Alternatively, you can use the class factory _TFirebaseConfiguration.Storage_ to get an instance of _TFirebaseStorage_.

The method _Get_ retrieves the file header record as [_IStorageObject_](https://github.com/SchneiderInfosystems/FB4D/wiki/FB4D-Reference-IStorageObject) from one distinct file (object) from the storage.
The `ObjectName` contains the file name with its path.
```
function GetSynchronous(const ObjectName: string): IStorageObject;
```

To upload a new file the method _UploadFromStream_ takes a stream and stores it into the storage by the given _ObjectName_. If the file or object already exists, it will be overwritten by this method. The _ContentType_ defines the file type.

```
function UploadSynchronousFromStream(Stream: TStream;
  const ObjectName: string; ContentType: TRESTContentType): IStorageObject;
```

Use the following method to delete a file from the storage addressed by the _ObjectName_:

```
procedure DeleteSynchronous(const ObjectName: string);
```