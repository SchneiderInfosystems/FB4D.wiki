## Interface _IFirebaseStorage_

This interface provides all functions for accessing the _Firestore Cloud Storage_. The interface will be created by the constructor of the class _TFirebaseStorage_ in the unit _FB4D.Storage_. The constructor expects as a parameter the **Bucket Name** of the _Firebase Project_ and an instance of the interface _IFirebaseAuthentication_ that is in the state _signed-in_. You will find the bucket name in the _Firebase Console_ in the storage tab. The bucket name is the storage address `gs://<your bucket name>` thereby you must remove the prefix `gs://`.
 
```pascal
var
  Storage: IFirebaseStorage;
begin
  Storage := TFirebaseStorage.Create(<BucketName: string>, <IFirebaseAuthentication>);
```
Alternatively, you can use the class factory _TFirebaseConfiguration.Storage_ to get an instance of _TFirebaseStorage_.

### Get Storage Object

The method _Get_ retrieves the file header record as [_IStorageObject_](https://github.com/SchneiderInfosystems/FB4D/wiki/FB4D-Reference-IStorageObject) from one single file object of the storage.
The `ObjectName` of type `TObjectName` which is a proxy for a string contains the filename with path.

```pascal
function GetSynchronous(const ObjectName: TObjectName): IStorageObject;
```

The following method is provided for asynchronous access: 

```pascal
procedure Get(const ObjectName: TObjectName; OnGetStorage: TOnStorage; OnGetError: TOnStorageError); 

type
  TOnStorage = procedure(const ObjectName: TObjectName; Obj: IStorageObject) of object;
  TOnStorageError = procedure(const ObjectName: TObjectName; const ErrMsg: string) of object;
```

> [!NOTE]
> In the former version until V1.2 this method was provided with an additional `RequestID` parameter so that in the two callback functions the get request could be assigned on the basis of this ID.  This interface is now simplified and in the callback, the object name with path references the request. The previous method is marked as deprecated and will be removed with version 1.3.
> In the call chain of the asynchronous calls _Get_ and _DownloadToStream_ it could happen up to version 1.2 that _IStorageObject_ objects were released too early and that results in sporadical errors that were difficult to find. To avoid this, the _TFirebaseStorage_ class now manages a list of storage object references, and only releases them when the _IStorageObject_ is deleted or the class _FirebaseStorage_ gets free. 

### Upload Storage Files from Stream

To upload a new file the method _UploadFromStream_ or _UploadSynchronousFromStream_ takes a stream and stores it into the storage by the given _ObjectName_. If the file or object already exists, it will be overwritten by this method. The _ContentType_ defines the file type.

```pascal
function UploadSynchronousFromStream(Stream: TStream;
  const ObjectName: TObjectName; ContentType: TRESTContentType): IStorageObject;

procedure UploadFromStream(Stream: TStream; const ObjectName: TObjectName;
  ContentType: TRESTContentType; OnUpload: TOnStorage; OnUploadError: TOnStorageError);

```

### Delete Storage Files

Use one of the following methods to delete a file from the storage addressed by the _ObjectName_:

```pascal
procedure DeleteSynchronous(const ObjectName: TObjectName);

procedure Delete(const ObjectName: TObjectName; OnDelete: TOnDeleteStorage; OnDelError: TOnRequestError);
```

### Optional Cache for Storage Objects

Version 1.2 brings new long-term storage of loaded memory files so that the heavy objects do not have to be reloaded from the Google Server at every application start. Each time an object is accessed, a check is made to see whether a newer version is available on the server than the one in the cache.
This function is deliberately kept as an option. The use of the cache for the _Storage_ does not make sense for all applications. 
To use this storage cache, the _SetupCacheFolder_ method must be called before the first storage access can be done. This method scans the contents of the entire Storage Folder and generates the MD5 hash code for each file, which takes some time. But this job is done in a background thread so that the application remains responsive. 

```pascal
procedure SetupCacheFolder(const FolderName: string;
  MaxCacheSpaceInBytes: int64 = cDefaultCacheSpaceInBytes);
```
It is recommended to pass a hidden folder in the _FolderName_ parameter so that an average user does not come into contact with the contents of this folder. For this purpose e.g. `TPath.GetHomePath + '\<ApplicationName>'` can be used as _FolderName_. The default cache size is currently set to 500 MByte. Change and set this parameter carefully if necessary, because a cache that is too small in normal operation will only slow down your application. On the other hand, it is important that files that are no longer needed over a long period of operation are also removed from the cash. For this, the method _SetupCacheFolder_ removes the oldest files from the cache when the memory size is exceeded the specified amount. Also with new uploads and downloads, the memory size is supervised, and if necessary older files are removed again. Note that the entire folder is managed by _TFirebaseStorage_ and therefore no additional files may be stored in this folder. The background thread started by _SetupCacheFolder _ takes a moment depending on content size and access speed. Although the later access to the cache is secured with a _Critical Section_, it is strongly recommended to wait for the end of the scan and their following cleanup before the application starts accessing the storage. For this purpose, the following function can be queried to display an animation during startup. 
```pascal
function IsCacheScanFinished: boolean;
```
To clear the cache in the rare cases during the program runtime, the following function is available.
```pascal
procedure ClearCache;
```
To know the cache load, the following function can be used.
```pascal
function CacheUsageInPercent: extended;
```
To detect a cache overflow, the following flag informs when a newly loaded file must already be removed again due to too-small cache size. You can check this flag after each storage download. 
```pascal
function IsCacheOverflowed: boolean;
```
Internally, the FirebaseStorage needs to know if the cache is being used. The following function, which can also be called from the application, serves this purpose. 
```pascal
function IsCacheInUse: boolean;
```
It is not intended to stop the cache function during program runtime.



