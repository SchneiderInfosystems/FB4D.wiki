# FB4D Interface Reference

This document describes all **FB4D** class interfaces locatable in the unit _FB4D.Interfaces_. To simplify the interface description the synchronous method call will be described only. The asynchronous method requires the same parameters together with two call back methods for success and failure situation. Keep in mind that for asynchronous calls the caller class must be alive as long the call is ongoing.

## Interfaces for Firebase Authentication

Before you can addressing any other _Firebase Service_ every application has to call the _Firebase Authentication Service_ in order to get an authentication token.
 
### Interface _IFirebaseAuthentication_

This interface provides all functions for accessing the _Firebase Authentication Service_. The interface will be created by the constructor of the class _TFirebaseAuthentication_ in the unit _FB4D.Authentication_. The constructor expects the **Web API Key** of the _Firebase Project_ as parameter .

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

_Rom was not built in one day. That is why this chapter and the followings are still under construction. Please visit this page in few days again._

### Interface _ITokenJWT_

## Interfaces for Real Time Database 


### Interface _IRealTimeDB_

### Interface _IFirebaseEvent_

## Interfaces for Firestore (Beta) Database

### Interface _IFirestoreDatabase_

### Interface _IQueryFilter_

### Interface _IStructuredQuery_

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
