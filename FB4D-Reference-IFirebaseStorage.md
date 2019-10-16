### Interface _IFirebaseStorage_

This interface provides all functions for accessing the _Firestore Cloud Storage_. The interface will be created by the constructor of the class _TFirebaseStorage_ in the unit _FB4D.Storage_. The constructor expects as a parameter the **Bucket Name** of the _Firebase Project_ and an instance of the interface _IFirebaseAuthentication_ that is in the state _signed-in_. You will find the bucket name in the _Firebase Console_ in the storage tab. The bucket name is the storage address `gs://<your bucket name>` thereby you must remove the prefix `gs://`.
 
```
var
  Storage: IFirebaseStorage;
begin
  Storage := TFirebaseStorage.Create(<BucketName: string>, <IFirebaseAuthentication>);
```
Alternatively, you can use the class factory _TFirebaseConfiguration.Storage_ to get an instance of _TFirebaseStorage_.


This chapter is still under construction.
Come back in a few days.
