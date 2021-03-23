## Interface _IFirebaseStorage_

This interface provides all functions for accessing the _Firestore Cloud Storage_. The interface will be created by the constructor of the class _TFirebaseStorage_ in the unit _FB4D.Storage_. The constructor expects as a parameter the **Bucket Name** of the _Firebase Project_ and an instance of the interface _IFirebaseAuthentication_ that is in the state _signed-in_. You will find the bucket name in the _Firebase Console_ in the storage tab. The bucket name is the storage address `gs://<your bucket name>` thereby you must remove the prefix `gs://`.
 
```
var
  Storage: IFirebaseStorage;
begin
  Storage := TFirebaseStorage.Create(<BucketName: string>, <IFirebaseAuthentication>);
```
Alternatively, you can use the class factory _TFirebaseConfiguration.Storage_ to get an instance of _TFirebaseStorage_.

### Get Storage Object

The method _Get_ retrieves the file header record as [_IStorageObject_](https://github.com/SchneiderInfosystems/FB4D/wiki/FB4D-Reference-IStorageObject) from one single file object of the storage.
The `ObjectName` of type `TObjectName` which is a proxy for a string contains the filename with path.

```
function GetSynchronous(const ObjectName: TObjectName): IStorageObject;
```

The following method is provided for asynchronous access: 

```
procedure Get(const ObjectName: TObjectName; OnGetStorage: TOnStorage; OnGetError: TOnStorageError); 

type
  TOnStorage = procedure(const ObjectName: TObjectName; Obj: IStorageObject) of object;
  TOnStorageError = procedure(const ObjectName: TObjectName; const ErrMsg: string) of object;
```

**Hints:** 
* In the former version until V1.2 this method was provided with an additional `RequestID` parameter so that in the two callback functions the get request could be assigned on the basis of this ID.  This interface is now simplified and in the callback, the object name with path references the request. The previous method is marked as deprecated and should be replaced by version 1.3.
* In the call chain of the asynchronous calls _Get_ and _DownloadToStream_ it could happen up to version 1.2 that _IStorageObject_ objects were released too early and that results in sporadical errors that were difficult to find. To avoid this, the _TFirebaseStorage_ class now manages a list of storage object references, and only releases them when the _IStorageObject_ is deleted or the class _FirebaseStorage_ gets free. 

### Upload Storage Files from Stream

To upload a new file the method _UploadFromStream_ or _UploadSynchronousFromStream_ takes a stream and stores it into the storage by the given _ObjectName_. If the file or object already exists, it will be overwritten by this method. The _ContentType_ defines the file type.

```
function UploadSynchronousFromStream(Stream: TStream;
  const ObjectName: TObjectName; ContentType: TRESTContentType): IStorageObject;

procedure UploadFromStream(Stream: TStream; const ObjectName: TObjectName;
  ContentType: TRESTContentType; OnUpload: TOnStorage; OnUploadError: TOnStorageError);

```

### Delete Storage Files

Use one of the following methods to delete a file from the storage addressed by the _ObjectName_:

```
procedure DeleteSynchronous(const ObjectName: TObjectName);

procedure Delete(const ObjectName: TObjectName; OnDelete: TOnDeleteStorage; OnDelError: TOnRequestError);
```