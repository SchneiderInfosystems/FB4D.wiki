# FB4D Interface Reference

This document describes all **FB4D** class interfaces locatable in the unit _FB4D.Interfaces_. To simplify the interface description the synchronous method call will be described only. The asynchronous method requires the same parameters together with two call back methods for success and failure situation. Keep in mind that for asynchronous calls the caller class must be alive as long the call is ongoing.

## Interfaces for Firebase Authentication

Before you can address any other _Firebase Service_ every application has to call the _Firebase Authentication Service_ in order to get an authentication token.
 
[Interface _IFirebaseAuthentication_](FB4D-Reference-IFirebaseAuthentication)

[Interface _IFirebaseUser_](FB4D-Reference-IFirebaseUser)

[Interface _ITokenJWT_](FB4D-Reference-ITokenJWT)

## Interfaces for Real-Time Database 

The _Firebase Real-Time Database_ is a NoSQL cloud database for store and synchronize data between multiple client applications. The data is stored as a large JSON tree. Applications can register an event handler to monitor to all changes in and under a JSON node.  

[Interface _IRealTimeDB_](FB4D-Reference-IRealTimeDB)

[Interface _IFirebaseEvent_](FB4D-Reference-IFirebaseEvent)

## Interfaces for Firestore Database

The _Firestore Database_ is newer than the _Realtime Database_ and better scalable and more flexible. It allows queries comparable to SQL databases. Unfortunately, _Firestore_ does not offer a REST API interface for listening to changes in the database. Therefore, *FB4D* cannot offer such a listener handler currently.

[Interface _IFirestoreDatabase_](FB4D-Reference-IFirestoreDatabase)

[Interface _IStructuredQuery_](FB4D-Reference-IStructuredQuery)

[Interface _IQueryFilter_](FB4D-Reference-IQueryFilter)

[Interface _IFirestoreDocument_](FB4D-Reference-IFirestoreDocument)

[Interface _IFirestoreDocuments_](FB4D-Reference-IFirestoreDocuments)

## Interface for Firebase Functions

### Interface _IFirebaseFunctions_ 

## Interface for Firebase Storage

### Interface _IFirebaseStorage_

### Interface _IStorageObject_

## Interfaces for access the Firebase REST API 

These two interfaces are ordinarily used internally in the library only. 

[Interface _IFirebaseRequest_](FB4D-Reference-IFirebaseRequest)

[Interface _IFirebaseResponse_](FB4D-Reference-IFirebaseResponse)
