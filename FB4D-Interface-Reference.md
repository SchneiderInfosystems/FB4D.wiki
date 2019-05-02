# FB4D Interface Reference

This document describes all **FB4D** class interfaces locatable in the unit _FB4D.Interfaces_. To simplify the interface description the synchronous method call will be described only. The asynchronous method requires the same parameters together with two call back methods for success and failure situation. Keep in mind that for asynchronous calls the caller class must be alive as long the call is ongoing.

## Interfaces for Firebase Authentication

Before you can addressing any other _Firebase Service_ every application has to call the _Firebase Authentication Service_ in order to get an authentication token.
 
[Interface _IFirebaseAuthentication_](FB4D-Reference-IFirebaseAuthentication)

[Interface _IFirebaseUser_](FB4D-Reference-IFirebaseUser)

[Interface _ITokenJWT_](FB4D-Reference-ITokenJWT)

## Interfaces for Real Time Database 

_Rom was not built in one day. That is why this chapter and the followings are still under construction. Please visit this page in few days again._

### Interface _IRealTimeDB_

### Interface _IFirebaseEvent_

## Interfaces for Firestore Database

[Interface _IFirestoreDatabase_](FB4D-Reference-ITokenJWT)

[Interface _IStructuredQuery_](FB4D-Reference-IStructuredQuery)

[Interface _IQueryFilter_](FB4D-Reference-IQueryFilter)

### Interface _IFirestoreDocument_

### Interface _IFirestoreDocuments_

## Interface for Firebase Functions

### Interface _IFirebaseFunctions_ 

## Interface for Firebase Storage

### Interface _IFirebaseStorage_

### Interface _IStorageObject_

## Interfaces for access the Firebase REST API 

These two interfaces are ordinarily used internally in the library only. 

### Interface _IFirebaseRequest_

The class _TFirebaseRequest_ in the unit _FB4D.Request_ implements this class for send synchronous and asynchronous REST API requests to all _Firebase Services_.

The constructor for _TFirebaseRequest_ expects the base URI of the _Firebase Service_. The _RequestID_ is for asynchronous calls to identify the request within the callback functions. For synchronous calls the _RequestID_ is not required. Most _Firebase Service_ expects authentication. For this purpose the _IFirebaseAuthentication_ is used.
 
```
constructor TFirebaseRequest.Create(const BaseURI: string; 
  const RequestID: string = '';
  Auth: IFirebaseAuthentication = nil);
```
### Interface _IFirebaseResponse_

The class _TFirebaseResponse_ in the unit _FB4D.Response implements this class.  The function _TFirebaseRequest.SendRequestSynchronous_ returns this interface directly. In the asynchronous function _SendRequest_ this interface will be returned in the success callback function. 
