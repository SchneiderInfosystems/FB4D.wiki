# FB4D Interface Reference

This document describes all **FB4D** class interfaces locatable in the unit _FB4D.Interfaces_. To simplify the interface description the synchronous method call will be described only. The asynchronous method requires the same parameters together with two call back methods for success and failure situation. Keep in mind that for asynchronous calls the caller class must be alive as long the call is ongoing.

## Interface for Firebase Configuration and Class Factory

The interface _IFirebaseConfiguration_ provides an easy way to access all other interfaces of _FB4D_. It contains a class factory to store the instances of the interface to authentication, both databases, the storage, and the Firebase functions. 
```
  IFirebaseConfiguration = interface(IInterface)
    function Auth: IFirebaseAuthentication;
    function RealTimeDB: IRealTimeDB;
    function Database: IFirestoreDatabase;
    function Storage: IFirebaseStorage;
    function Functions: IFirebaseFunctions;
  end;
```

There are two ways to create an instance of the class _TFirebaseConfiguration_:
Either you pass all credentials of the firebase project as parameters or you let parse the google-services JSON file to retrieve these parameters at application run time.

## Interfaces for Firebase Authentication

In most applications, you will not call any other _Firebase services_ until you have received an authentication token using the _Firebase Authentication Service_. For a quick and dirty application (e.g. _RTDB_SimpleReadWrite_ of the _FB4D Sample Projects_), you can also use a service without such an authentication token. In this case, however, you must disable all access rules for _Firebase_.
 
[Interface _IFirebaseAuthentication_](FB4D-Reference-IFirebaseAuthentication)

[Interface _IFirebaseUser_](FB4D-Reference-IFirebaseUser)

[Interface _ITokenJWT_](FB4D-Reference-ITokenJWT)

## The self Registration Workflow implemented in `FB4D.SelfRegistrationFra.pas`

Often, a self-registration workflow is used for e-mail/password authorization, in which users register themselves.
For this purpose, the FB4D offers a prepared frame that checks in the first step whether an e-mail address has already been registered. If the email is known, the password must be entered and checked. The user can reset his password. He receives a mail directly from the Firebase Authentication Server and sets his password outside the application.
If the e-mail is unknown, ie when logging in for the first time, a new user is registered and an initial password must be entered. In addition, the frame also supports automatically sign-in by using the last saved refresh token. 

This whole workflow is implemented in the unit SelfRegistrationFra.pas and can be easily integrated into your application.

![Self Registration Diagram](DiagramSelfRegistration.svg)

There are two start methods available:

    procedure TFraSelfRegistration.Initialize(Auth: IFirebaseAuthentication;
       OnUserLogin: TOnUserResponse; const LastRefreshToken, LastEMail: string; 
       AllowSelfRegistration: boolean);

Or in cases where the Authentification object shall be initialized not before first use, the following method can be used:

    procedure TFraSelfRegistration.InitializeAuthOnDemand(OnGetAuth: TOnGetAuth;
      OnUserLogin: TOnUserResponse; const LastRefreshToken, LastEMail: string; 
      AllowSelfRegistration: boolean);

The parameters _LastRefreshToken_, _LastEMail_, and _AllowSelfRegistration_ are optional. If automatically sign-in shall not be used, the _LastRefreshToken_ should be empty. If the self-registration part shall not be activated, you have to set _AllowSelfRegistration_ to _false_.

As soon a user is valid signed-in the application will be notified by the OnUserResponse callback method:

    TOnUserResponse = procedure(const Info: string; User: IFirebaseUser) of object;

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

The _Firebase Cloud Functions_ lets you automatically run backend-code called from your application. 

[Interface _IFirebaseFunctions_](FB4D-Reference-IFirebaseFunctions)

## Interface for Firebase Storage

The _Firebase Storage_ stores any kind of files in a directory structure. For more information about the Firebase Storage read first the [Google Cloud Storage Documentation](https://cloud.google.com/storage).

[Interface _IFirebaseStorage_](FB4D-Reference-IFirebaseStorage)

[Interface _IStorageObject_](FB4D-Reference-IStorageObject)

## Interfaces for access the Firebase REST API 

The following two interfaces are normally used internally in the library only.

[Interface _IFirebaseRequest_](FB4D-Reference-IFirebaseRequest)

[Interface _IFirebaseResponse_](FB4D-Reference-IFirebaseResponse)
