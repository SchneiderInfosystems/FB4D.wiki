## Interface _IStorageObject_

The _IStorageObject_ returns all information about the stored file. Additionally, it allows downloading the file to a stream by the following synchronous method:

```pascal
procedure DownloadToStreamSynchronous(Stream: TStream);
```

To download the file asynchronously from the main thread, use the following method:

```pascal
procedure DownloadToStream(Stream: TStream; OnSuccess: TOnDownload; OnError: TOnDownloadError);

type
  TOnDownload = procedure(Obj: IStorageObject) of object;
  TOnDownloadError = procedure(Obj: IStorageObject; const ErrorMsg: string) of object; 
  TOnStorageError = procedure(const ObjectName: TObjectName; const ErrMsg: string) of object;
```

There is a second overloaded method with a different call back method for error situations, where only the object name is returned instead of the storage object:

```pascal
procedure DownloadToStream(Stream: TStream; OnSuccess: TOnDownload; OnError: TOnStorageError); overload;

type
  TOnStorageError = procedure(const ObjectName: TObjectName; const ErrMsg: string) of object;
```

Until version 1.2 the `ObjectName` was added as the first parameter. This method is marked now as deprecated and will be removed with version 1.3.

The function _ObjectName_ returns either the file name only or the full file name including the path from the _Storage_.
```pascal
function ObjectName(IncludePath: boolean = true): string;
```
The next function returns only the path where the file is stored:
```pascal
function Path: string;
```
The next function returns the parent folder name:
```pascal
function LastPathElement: string;
```
The next function returns the file type:
```pascal
function ContentType: string;
```
The next function returns the file size in bytes:
```pascal
function Size: Int64;
```
The next function returns the bucket name of the file:
```pascal
function Bucket: string;
```
The next function returns the creation date and time in UTC or local time:
```pascal
function createTime(TimeZone: TTimeZone = tzLocalTime): TDateTime;
```
The next function returns the date and time of the last update in UTC or local time:
```pascal
function updateTime(TimeZone: TTimeZone = tzLocalTime): TDatetime;
```
By default, the _Storage_ provides a download URL for each object. To download the file later the `DownloadUrl` contains this Url.
```pascal
function DownloadUrl: string;
```
The generated crypto token for the download URL is accessible also by the next function:
```pascal
function DownloadToken: string;
```
For a quick comparison of a locally stored file with the file in the _Storage_, you can use the MD5 hash code.
```pascal
function MD5HashCode: string;
```
The next function returns the storage class name. For more information see the [Firebase documentation about storage classes](https://cloud.google.com/storage/docs/storage-classes).
```pascal
function storageClass: string;
```
The next function returns the _Etag_. For more information see the [Firebase documentation about hashes and etags in the storage](https://cloud.google.com/storage/docs/hashes-etags)
```pascal
function etag: string;
```
The next two functions return the metadata for generation number. For more information see the
[Firebase documentation about Generation numbers and preconditions in the storage](https://cloud.google.com/storage/docs/generations-preconditions)
```pascal
function generation: Int64;
function metaGeneration: Int64;
```
If the cache function is used, the following method returns the local file name for storing the storage object within the cache folders. To avoid mapping the paths in the storage to the local directory, the cache file name is formed from the hash code of the entire storage path. As a side effect, the content of the storage cache is also obfuscated and the user does not see the file names from the storage in plain text. However, the file content is not obfuscated.
```pascal
function CacheFileName: string;
```
> [!NOTE]
> Custom metadata is currently not supported by _FB4D_.