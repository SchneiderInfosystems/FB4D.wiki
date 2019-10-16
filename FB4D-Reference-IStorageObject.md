### Interface _IStorageObject_

The _IStorageObject_ returns all information about the stored file. Additionally, it allows downloading the file to a stream by the following method:
```
procedure DownloadToStreamSynchronous(Stream: TStream);
````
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

To download the file later the `DownloadUrl` contains the Url.

    function DownloadUrl: string;

This chapter is still under construction.
Come back in a few days.

    function DownloadToken: string;
    function MD5HashCode: string;
    function storageClass: string;
    function etag: string;
    function generation: Int64;
    function metaGeneration: Int64;
