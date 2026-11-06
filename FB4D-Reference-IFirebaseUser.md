### Interface _IFirebaseUser_

This interface provides only getter functions that are used to retrieve details of the user profile and the access token.

#### Get User Identification **UID** 

To identify a user, Firebase defines the **UID** as a random string of 28 characters of the following alphabet:
```pascal
ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789 
```
Check if the UID is available and retrieve the UID of the user:
```pascal
function IsUIDAvailable: boolean;
function UID: string;
```

#### Get EMail Address

Check if an email address exists:
```pascal    
function IsEMailAvailable: boolean;
```
Check whether the email is for an existing account:
```pascal
function IsEMailRegistered: TThreeStateBoolean;
```
Returns true if the user's email is verified:
```pascal
function IsEMailVerified: TThreeStateBoolean;
```
Retrieve the email address of the user:
```pascal
function EMail: string;
```

#### Get User Display Name

Normally, the user's display name allows the user to choose freely and is used for display within an application (for example, a chat). Note that Firebase does not ensure that there is only one user with the same name for this field.

```pascal
function IsDisplayNameAvailable: boolean;
function DisplayName: string;
```

#### Get Photo URL for User Avatar or Photo

To identify the user via a photo or avatar the PhotoURL can be used:
```pascal
function IsPhotoURLAvailable: boolean;
function PhotoURL: string;
```
#### Get User Account State and Timestamps
Returns true if the user account was disabled:
```pascal
function IsDisabled: TThreeStateBoolean;
```
Returns true if the user new created:
```pascal
function IsNewSignupUser: boolean;
```
Returns true if the user has enrolled Multi-Factor Authentication (MFA / TOTP):
```pascal
function IsMfaEnrolled: boolean;
```
Is the timestamp of the last login available?
```pascal
function IsLastLoginAtAvailable: boolean;
```
Timestamp of the last login:
```pascal
function LastLoginAt(TimeZone: TTimeZone = tzLocalTime): TDateTime;
```
When was the user registered in _Firebase_?
```pascal
function IsCreatedAtAvailable: boolean;
function CreatedAt(TimeZone: TTimeZone = tzLocalTime): TDateTime;
```    
#### Get Token Details and Claim Fields

Return the access token as a string:
```pascal
function Token: string;
```
When will the access token be expired:
```pascal
function ExpiresAt: TDateTime;
```
In order to refresh the access token without to re-sign-in the refresh-token needs to be sent to the _Firebase Authentication Service_. This will be done usually automatically within the FB4D. Use the following function to retrieve the update token:
```pascal
function RefreshToken: string;
```
The following 3 functions are available only when the conditional compiling switch _TOKENJWT_ is defined. For more details see the next chapter _ITokenJWT_    
```pascal
function TokenJWT: ITokenJWT;
```
This function returns a list with all claim field names in the _JWTToken_. In addition to the standard fields of the _Firebase Authorization Service_, it is possible to add also project-specific fields on server side by writing a _Firebase Function_ that extends the _JWTToken_. This can be used for example to integrate an own access level into the token.
```pascal
function ClaimFieldNames: TStrings;
```
This function returns the content of a claim-field as a JSON value. 
```pascal
function ClaimField(const FieldName: string): TJSONValue;
```