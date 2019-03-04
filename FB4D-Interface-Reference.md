# FB4D Interface Reference

This document describes all **FB4D** class interfaces locatable in the unit _FB4D.Interfaces_. To simplify the interface description the synchronous method call will be described only. The asynchronous method requires the same parameters together with two call back methods for success and failure situation. Keep in mind that for asynchronous calls the caller class must be alive as long the call is ongoing.

## Interfaces for Firebase Authentication

Before you can addressing any other _Firebase Service_ every application has to call the _Firebase Authentication Service_ in order to get an authentication token.
 
### Interface _IFirebaseAuthentication_

This interface provides all functions for accessing the _Firebase Authentication Service_. The interface will be created by the constructor of the class _TFirebaseAuthentication_ in the unit _FB4D.Authentication_. The constructor expects the **Web API Key** of the _Firebase Project_ as parameter.

```
constructor TFirebaseAuthentication.Create(const ApiKey: string);
```

The function _SignUpWithEMailAndPasswords_ lets do the self registering of the users with an email address and a personal password. In case of success the method returns an object for the interface [_IFirebaseUser_](#interface-ifirebaseuser). If a new user cannot be registered the synchronous call throws an exception of the class _EFirebaseAuthentication_ or _EFirebaseUser_.

```
function SignUpWithEmailAndPasswordSynchronous(const Email,
  Password: string): IFirebaseUser;
```

After initial registration, the user can re-login using his e-mail address and password using the  _SignInWithEmailAndPassword_ method.

```
function SignInWithEmailAndPasswordSynchronous(const Email,
  Password: string): IFirebaseUser;
```
If the user has lost their password, they can request an email from the Firebase Authentication Service in order to get link for entering a new password. 

```
procedure SendPasswordResetEMailSynchronous(const Email: string);
```

For non-security-sensitive applications, an anonymous login by the following method can also be used.
```
function SignInAnonymouslySynchronous: IFirebaseUser;
```

To check whether an email address is already registered, the method _FetchProvidersForEMail_ can be used. It returns true if the email is already registered. Furthermore, the string list contains the provider names of the applied authentication methods.

```
function FetchProvidersForEMailSynchronous(const EMail: string;
  Strings: TStrings): boolean;
```

The next function retrieves details of the profile of the signed-in user.
 
```
function GetUserDataSynchronous: TFirebaseUserList;
```

The next method allows the user to change elements of his profile. To simplify the interface, only one method was provided. It allows to change 4 independent parameters of the user profile at once. For parameters that you do not want to change, simply pass an empty parameter string.

```
procedure ChangeProfileSynchronous(const EMail, Password, DisplayName, 
  PhotoURL: string);
```

For users who want to remove their self-registered account again, the following method is available. Keep in mind that the Firebase Rest API does not provide a function to delete foreign user accounts, because there is no concept of an administrator user level available, as the Firebase Console does. Of course you can built an own access level on the top of the firebase user by creating an own user collection. Than you are also able to introduce this additional access level into the user token claim in order to build a secure access concept. But this requires own data structures and Firebase functions which follows your user access concept.

```
procedure DeleteCurrentUserSynchronous;
```

The token obtained by the sign-in process usually expires after one hour. FB4D offers automated token renewal on all Firebase services. For a manual token renewal the following function returns true if the token was refreshed:
```
function CheckAndRefreshTokenSynchronous: boolean;
```
To simplify the asynchronous method call, the check function has been omitted here. For the previous expiration check you can call the getter function _NeedTokenRefresh_. It compares the expiration time of the token with the current time of the Firebase server.
```
procedure RefreshToken(OnTokenRefresh: TOnTokenRefresh;
  OnError: TOnRequestError);
```

The REST API  of the _Firebase Authentication Service_ does not provide logoff functionality. Therefore, the next method sets the internal class states to "logged out" only.
```
procedure SignOut;
```

The interface _IFirebaseAuthentication_ provides with the `function Authenticated: boolean` an easy check if the user is signed-in.

For retrieving the token as string call the function _Token_. In order to extract the token's headers and claims FB4D can return by _TokenJWT_ an instance of [_ITokenJWT_](#interface-itokenjwt). The expiration timestamp of the token can be get by the `function TokenExpiryDT: TDateTime`. The function _NeedTokenRefresh_ returns true if the token needs to be refreshed. For this purpose an additional _RefreshToken_ will be sent to the authentication service.

### Interface _IFirebaseUser_

This interface provides only getter functions that are used to retrieve details of the user profile and the access token.

#### Get User Identification **UID** 

To identify a user, Firebase defines the **UID** as a random string of 28 characters of the following alphabet:
```
ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789 
```

#### Get EMail Address

Check if an email address exists:
```    
function IsEMailAvailable: boolean;
```
Check whether the email is for an existing account:
```   
function IsEMailRegistered: TThreeStateBoolean;
```
Returns true if the user's email is verified:
```
function IsEMailVerified: TThreeStateBoolean;
```
Retrieve the email address of the user:
```
function EMail: string;
```

#### Get User Display Name

Normally, the user's display name allows the user to choose freely and is used for display within an application (for example, a chat). Note that Firebase does not ensure that there is only one user with the same name for this field.

```
function IsDisplayNameAvailable: boolean;
function DisplayName: string;
```

#### Get Photo URL for User Avatar or Photo

To identify the user via a photo or avatar the PhotoURL can be used:
```
function IsPhotoURLAvailable: boolean;
function PhotoURL: string;
```
#### Get User Account State and Timestamps
Returns true if the user account was disabled:
```
function IsDisabled: TThreeStateBoolean;
```
Returns true if the user new created:
```
function IsNewSignupUser: boolean;
```
Is the timestamp of the last login available?
```
function IsLastLoginAtAvailable: boolean;
```
Timestamp of the last login:
```
function LastLoginAt: TDateTime;
```
When was the user registered in _Firebase_?
```
function IsCreatedAtAvailable: boolean;
function CreatedAt: TDateTime;
```    
#### Get Token Details and Claim Fields

Return the access token as string:
```
function Token: string;
```
When will the access token be expired:
```
function ExpiresAt: TDateTime;
````
In order to refresh the access token without to re-sign-in the refresh-token needs to be send to the _Firebase Authentication Service_. This will be done usually automatically within the FB4D. For getting the refresh token use the following function:
```
function RefreshToken: string;
```
The following 3 functions are available only when the conditional compiling switch _TOKENJWT_ is defined. For more details see the next chapter _ITokenJWT_    
```
function TokenJWT: ITokenJWT;
```
This functions returns a list with all claim field names in the _JWTToken_. In addition to the standard fields of the _Firebase Authorization Service_, it is possible to add also project specific fields on server side by writing an _Firebase Function_ that extends the _JWTToken_. This can be used for example to integrate an own access level into the token.
```
function ClaimFieldNames: TStrings;
```
This functions returns the contant of a claim field as JSON value. 
```
function ClaimField(const FieldName: string): TJSONValue;
```

### Interface _ITokenJWT_

This interface is implemented in the unit _FB4D.OAuth_ but usually you do not need to create an instance of this class by yourself because you get an object with this interface by the getter method _IFirebaseAuthentication.TokenJWT_.

With the `VerifySignature: boolean` method, the _FB4D_ library offers you to proof cryptographically the authenticity of the token by checking the signature of the token with Google's public key. For this purpose _FB4D_ loads a _X509_ certificate from the Google web services and extracts the public key from the certificate. 

For this complex cryptographic functions the _FB4D_ uses the _OpenSSL_ library. Depending on the Operation system you have to install the binaries of OpenSSL or you can deploy the library files **libeay32.dll** and **ssleay32.dll** (for Windows platforms) together with your binaries. For more information about the compilation and installation of the _OpenSSL_ library see also the
[OpenSSL wiki](https://wiki.openssl.org/index.php/Compilation_and_Installation#OS_X).

Because the deployment of the _OpenSSL_ library files is on some platforms a little bit tricky and not all projects requires this high security level in order to prevent a man-in-the-middle-attack you have to define the condition compiling switch `TOKENJWT`  in order to get an object with the method _IFirebaseAuthentication.TokenJWT_. If this compiler switch is not defined the _IFirebaseAuthentication.TokenJWT_ will be returning always `nil` and you do not need to deploy any _OpenSSL_ library files.

The next two functions returns the header and the claim part of the _JWTToken_:
```
function GetHeader: TJWTHeader
function GetClaims: TJWTClaims
```
## Interfaces for Real Time Database 

_Rom was not built in one day. That is why this chapter and the followings are still under construction. Please visit this page in few days again._

### Interface _IRealTimeDB_

### Interface _IFirebaseEvent_

## Interfaces for Firestore Database

### Interface _IFirestoreDatabase_

This interface provides all functions for accessing the _Firestore Database_. The interface will be created by the constructor of the class _TFirebaseBase_ in the unit _FB4D.Firestore_. The constructor expects the **Project ID** of the _Firebase Project_ as parameter and an instance of the interface IFirebaseAuthentication that is in the state _signed-in_.

```
var
  Database: IFirestoreDatabase;
begin
  Database := TFirestoreDatabase.Create(<ProjectID: string>, <IFirebaseAuthentication>);
```

The method _Get_ retrieves one distinct document from a collection.
```
  function GetSynchronous(Params: TRequestResourceParam; QueryParams: TDictionary<string, string> = nil): IFirestoreDocuments;
```
  The following examples shows how a document with given document ID can be retrieved by using the asynchronous _Get_ method:
 
```
 Database.Get(['MyCollection', DocumentID: string], nil, OnDocuments, OnError); 
```

The method _CreateDocument_ allows to create an empty new document for a given document path.
```
    function CreateDocumentSynchronous(DocumentPath: TRequestResourceParam;
      QueryParams: TDictionary<string, string> = nil): IFirestoreDocument
```

The method _InsertOrUpdateDocument_ allows to store a complete document with set of fields. In case the document for the given _DocumentPath_ exists already this method overwrites the entire document.

```
function InsertOrUpdateDocumentSynchronous(
      DocumentPath: TRequestResourceParam; Document: IFirestoreDocument;
      QueryParams: TQueryParams = nil): IFirestoreDocument;
```

The method _PatchDocument_ allows to update only some fields of a document. For this purpuse the parameter _UpdateMask_ contains the list of fields which shall be overwriten from the given _DocumentPart_. The method returns the entire updated document.

```
    function PatchDocumentSynchronous(DocumentPath: TRequestResourceParam;
      DocumentPart: IFirestoreDocument; UpdateMask: TStringDynArray;
      Mask: TStringDynArray = []): IFirestoreDocument;
```

The method _Delete_ allows to delete a distinct document in a collection.

```
    function DeleteSynchronous(Params: TRequestResourceParam; QueryParams: TQueryParams = nil): IFirebaseResponse;
```
The status in the respose informs if the deletion was successfully done.

The method _IFirestoreDatabase.RunQuery_ allows to retrieve data from the _Firestore_ by using a structured query which is comparable to an SQL query statement. As parameter an instance to a [structured query](#interface-istructuredquery) is expected. It returns by [_IFirestoreDocuments_](#interface-_ifirestoredocuments) a list of documents that contains usually just one document.

```
function RunQuerySynchronous(StructuredQuery: IStructuredQuery): IFirestoreDocuments;
```

### Interface _IStructuredQuery_

This interface allows to create a query for retrieve data from the _Firestore Database_. The interface will be created by the class function ``TStructuredQuery.CreateForCollection`` in the unit _FB4D.Firestore_. 

This interface supports a fluent interface design. That is why the methods _QueryForFieldFilter_ and _QueryForCompositeFilter_ can be called in cascades because they returns the caller interface for adding a next query. 

The following sample illustrates how simple a query can build for retrieve all nodes of _MyCollection_ that contains a sub node _MyValue_ which fits to the content in the string variable _SearchValue_.

```
var
  Database: IFirestoreDatabase;
begin
  Database.RunQuery(
    TStructuredQuery.CreateForCollection('MyCollection').QueryForFieldFilter(
      TQueryFilter.StringFieldFilter('MyAttribute', woEqual, SearchValue:string)),
    OnDocuments, OnRequestError);
```

The above query fits to the follwing demo data. For a SearchValue _red_ the document with the ID _2MPuHwXjoMUuVeU9f34e _will be returned:

![Firebase console shows demo data for example query ](https://github.com/SchneiderInfosystems/FB4D/wiki/FirestoreExampleCollection.png)

The method ``QueryForCompositeFilter`` allows to combine several _IQueryFilter_ by applying the logical _And_ operator.

The following example shows a simple composite query for the search term: _(MyAttribute='red') and (MyVal <= 5.0)_

```
  Database.RunQuery(
    TStructuredQuery.CreateForCollection('MyCollection').QueryForCompositeFilter(
      coAnd,
      [TQueryFilter.StringFieldFilter('MyAttribute', woEqual, 'red'),
       TQueryFilter.BooleanFieldFilter('MyVal', woLessThan, 5.0)]),
    OnDocuments, OnRequestError)
```
Because the Delphi class interface uses automatic reference counting _ARC_ you do not need manually to get free the created instances of _IQueryFilter_ and _IStructuredQuery_. This enables the high efficent fluent design.

### Interface _IQueryFilter_

This interface allows to create a filter query for build a structured query in order to retrieve data from the _Firestore Database_. The interface will be created by the following class functions for all supported field types. 

```
    class function IntegerFieldFilter(const WhereFieldPath: string;
      WhereOperator: TWhereOperator; WhereValue: integer): IQueryFilter;

    class function DoubleFieldFilter(const WhereFieldPath: string;
      WhereOperator: TWhereOperator; WhereValue: double): IQueryFilter;

    class function StringFieldFilter(const WhereFieldPath: string;
      WhereOperator: TWhereOperator; const WhereValue: string): IQueryFilter;

    class function BooleanFieldFilter(const WhereFieldPath: string;
      WhereOperator: TWhereOperator; WhereValue: boolean): IQueryFilter;

    class function TimestampFieldFilter(const WhereFieldPath: string;
      WhereOperator: TWhereOperator; WhereValue: TDateTime): IQueryFilter; 
```
You need nothing else than this class functions from this interface. 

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
