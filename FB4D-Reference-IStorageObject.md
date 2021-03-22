### Interface _IStorageObject_

The _IStorageObject_ returns all information about the stored file. Additionally, it allows downloading the file to a stream by the following synchronous method:

```
procedure DownloadToStreamSynchronous(Stream: TStream);
```

To download the file asynchronously from the main thread, use the following method:

```
procedure DownloadToStream(const ObjectName: TObjectName; Stream: TStream;
  OnSuccess: TOnDownload; OnError: TOnDownloadError);

type
  TOnDownload = procedure(const ObjectName: TObjectName; Obj: IStorageObject) of object;
  TOnDownloadError = procedure(Obj: IStorageObject; const ErrorMsg: string) of object; 
```

The function _ObjectName_ returns either the file name only or the full file name including the path from the _Storage_.

    function ObjectName(IncludePath: boolean = true): string;

The next function returns only the path where the file is stored:

    function Path: string;

The next function returns the parent folder name:
 
    function LastPathElement: string;

The next function returns the file type:

    function ContentType: string;

The next function returns the file size in bytes:

    function Size: Int64;

The next function returns the bucket name of the file:

    function Bucket: string;

The next function returns the creation date and time in UTC time:

    function createTime: TDateTime;

The next function returns the date and time of the last update in UTC time:

    function updateTime: TDatetime;

By default, the _Storage_ provides a download URL for each object. To download the file later the `DownloadUrl` contains this Url.

    function DownloadUrl: string;

The generated crypto token for the download URL is accessible also by the next function:

    function DownloadToken: string;

For a quick comparison of a locally stored file with the file in the _Storage_, you can use the MD5 hash code.

    function MD5HashCode: string;

The next function returns the storage class name. For more information see the [Firebase documentation about storage classes](https://cloud.google.com/storage/docs/storage-classes).

    function storageClass: string;

The next function returns the _Etag_. For more information see the [Firebase documentation about hashes and etags in the storage](https://cloud.google.com/storage/docs/hashes-etags)

    function etag: string;

The next two functions return the metadata for generation number. For more information see the
[Firebase documentation about Generation numbers and preconditions in the storage](https://cloud.google.com/storage/docs/generations-preconditions)

    function generation: Int64;
    function metaGeneration: Int64;

**Hint:** Custom metadata is currently not supported by _FB4D_.