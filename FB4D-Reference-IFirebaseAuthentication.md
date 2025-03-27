### Interface _IFirebaseAuthentication_

This interface provides all functions for accessing the _Firebase Authentication Service_. The interface will be created by the constructor of the class _TFirebaseAuthentication_ in the unit _FB4D.Authentication_. The constructor expects the **Web API Key** of the _Firebase Project_ as a parameter.

```
constructor TFirebaseAuthentication.Create(const ApiKey: string);
```

The function _SignUpWithEMailAndPasswords_ let's do the self-registering of the users with an email address and a personal password. In case of success, the method returns an object for the interface [_IFirebaseUser_](FB4D-Reference-IFirebaseUser). If a new user cannot be registered the synchronous call throws an exception of the class _EFirebaseAuthentication_ or _EFirebaseUser_.

```
function SignUpWithEmailAndPasswordSynchronous(const Email,
  Password: string): IFirebaseUser;
```

After initial registration, the user can re-login using his e-mail address and password using the  _SignInWithEmailAndPassword_ method.

```
function SignInWithEmailAndPasswordSynchronous(const Email,
  Password: string): IFirebaseUser;
```
If the user has lost their password, they can request an email from the Firebase Authentication Service in order to get the link for entering a new password. 

```
procedure SendPasswordResetEMailSynchronous(const Email: string);
```

For non-security-sensitive applications, an anonymous login by the following method can also be used.
```
function SignInAnonymouslySynchronous: IFirebaseUser;
```
Note that the user ID changes each time you log in, so you can not create persistent user data.

The following function allows converting an anonymous user account into a persistent account by specifying the email and password.
```
function LinkWithEMailAndPasswordSynchronous(const EMail, Password: string): IFirebaseUser;
```
Therefore the user ID is retained and all user data collected during the anonymous login remains connected to the new persistent user account. After executing this command, you must first re-login with the new credentials because you need a new token for accessing firebase.

To check whether an email address is already registered, the method _FetchProvidersForEMail_ can be used. It returns true if the email is already registered. Furthermore, the string list contains the provider names of the applied authentication methods. When using this function, ensure that the email enumeration protection of Firebase Authentication Serivce is disabled (For more information see [Deactivate EMail Enumeration Protection](https://github.com/SchneiderInfosystems/FB4D/wiki/Self-Registration-Workflow#disable-the-email-enumeration-protection-within-the-firebase-console-before-using-this-workflow)).

```
function FetchProvidersForEMailSynchronous(const EMail: string;
  Strings: TStrings): boolean;
```

The next function retrieves details of the profile of the signed-in user.
 
```
function GetUserDataSynchronous: TFirebaseUserList;
```

The next method allows the user to change elements of his profile. To simplify the interface, only one method was provided. It allows changing 4 independent parameters of the user profile at once. For parameters that you do not want to change, simply pass an empty parameter string.

```
procedure ChangeProfileSynchronous(const EMail, Password, DisplayName, 
  PhotoURL: string);
```

For users who want to remove their self-registered accounts again, the following method is available. Keep in mind that the Firebase Rest API does not provide a function to delete foreign user accounts, because there is no concept of an administrator user level available, as the Firebase Console does. Of course, you can build your own access level on the top of the firebase user by creating your own user collection. Then you are also able to introduce this additional access level into the user token claim in order to build a secure access concept. But this requires own data structures and Firebase functions that follow your user access concept.

```
procedure DeleteCurrentUserSynchronous;
```

The token obtained by the sign-in process usually expires after one hour. FB4D offers automated token renewal on all Firebase services. For a manual token renewal the following function returns true if the token was refreshed:
```
function CheckAndRefreshTokenSynchronous(IgnoreExpiryCheck: boolean = false): boolean;
```
To simplify the asynchronous method call, the check function has been omitted here. For the previous expiration check, you can call the getter function _NeedTokenRefresh_. It compares the expiration time of the token with the current time of the Firebase server. If the optional flag `IgnoreExpiryCheck` will be set to true the token will be refreshed nevertheless if the token was not expired before.

The functions _RefreshToken_ renew the token as needed. The first function renews a token from the previous sign-in or sign-up action. The second function allows starting your application with _LastRefreshToken_ from your last application run. This enables automatic login to be integrated into your application. To store the _LastRefreshToken_ is much safer than to store a secret user password. The functions _GetRefreshToken_ will be called typically at the end of the application to store the refresh token in case where auto logon is desired. For higher security, this refresh token should be stored encrypted. 

```
procedure RefreshToken(OnTokenRefresh: TOnTokenRefresh;
  OnError: TOnRequestError); overload;
procedure RefreshToken(const LastRefreshToken: string;
  OnTokenRefresh: TOnTokenRefresh; OnError: TOnRequestError); overload;
function GetRefreshToken: string;
```

The REST API  of the _Firebase Authentication Service_ does not provide logoff functionality. Therefore, the next method sets the internal class states to "logged out" only.
```
procedure SignOut;
```

The interface _IFirebaseAuthentication_ provides with the `function Authenticated: boolean` an easy check if the user is signed-in.

For retrieving the token as a string call the function _Token_. In order to extract the token's headers and claims, FB4D can return by _TokenJWT_ an instance of [_ITokenJWT_](#interface-itokenjwt). The expiration timestamp of the token can be got by the `function TokenExpiryDT: TDateTime` and is always calculated in local time. The function _NeedTokenRefresh_ returns true if the token needs to be refreshed. For this purpose, an additional _RefreshToken_ will be sent to the authentication service.

The following function allows starting of the verification of the user's email address. In order that the user can request this verification mail, he must be signed-in.
```
procedure SendEmailVerificationSynchronous;
```

The function `GetTokenRefreshCount: cardinal` returns the number of refreshed token since the application (framework) start.

The method `InstallTokenRefreshNotification` allows registering a callback method `TOnTokenRefresh`, which informs the main application in each case when the token is updated. In this callback method, you can, for example, store the last token in a safe place to offer automatic login at the next application start (for details see the FirestoreSimpleChat application).

The function `GetLastServerTime(TimeZone: TTimeZone = tzLocalTime):TDateTime` returns the last server access time in selectable time zone from the Firebase server.
