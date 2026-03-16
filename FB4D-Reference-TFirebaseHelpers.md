### Class _TFirebaseHelpers_

This class offers many helper class functions for different topics.
These functions are used internally by libray, but also help a lot when using the library. 
Only functions that are useful when using the library are described here.

#### Time Conversion 
```pascal
class function TFirebaseHelpers.CodeRFC3339DateTime(DateTimeStamp: TDateTime): string;
class function TFirebaseHelpers.DecodeRFC3339DateTime(DateTimeStamp: string): TDateTime;

class function TFirebaseHelpers.ConvertTimeStampToUTCDateTime(TimeStamp: Int64): TDateTime;

class function TFirebaseHelpers.ConvertRFC5322ToUTCDateTime(DateTime: string): TDateTime;
class function TFirebaseHelpers.ConvertRFC5322ToLocalDateTime(DateTime: string): TDateTime;

class function TFirebaseHelpers.ConvertTimeStampToLocalDateTime(Timestamp: Int64): TDateTime;
class function TFirebaseHelpers.ConvertToLocalDateTime(DateTimeStampUTC: TDateTime): TDateTime;
class function TFirebaseHelpers.ConvertToUTCDateTime(DateTimeStampLocal: TDateTime): TDateTime;
```
Application in Realtime Database: 
```pascal
var ServerTime: TDateTime;
    ServerTime := TFirebaseHelpers.ConvertTimeStampToLocalDateTime(
      (IRealTimeDB.GetServerVariablesSynchronous(cServerVariableTimeStamp, [])).as TJSONNumber).AsInt64);
```
#### Array of String 
```pascal
class function TFirebaseHelpers.ArrStrToCommaStr(Arr: array of string): string;
class function TFirebaseHelpers.ArrStrToQuotedCommaStr(Arr: array of string): string;
```
#### Strong cryptologic rand generator 

The following function makes it possible to generate cryptologically secure random patterns.
For this purpose there are 3 different 64-character sets available.
```pascal
type TCharBaseSet = (BASE64, ID64, IDPUSH64);
class function CryptoRandom64(NoOfChars: integer; CharBaseSet: TCharBaseSet): string;
```

> [!WARNING]
> Hint for Windows OS: When using this function within a console or service application ensure that `CoInitialize` is called before starting this function.

#### Auto ID 

To create an ID on the client side, the CreateAutoID function can be called up. There are different types of IDs for the two databases RTDB (FBID, PUSHID) and Firestore (FSID, FSPUSHID) and different purposes with and without TimeStamp integration. TimeStamp based IDs allow alphabetical sorting according to the most recent ID. 
```pascal
type TIDKind = (FBID {random 22 ID64 chars},
                PUSHID {timestamp and random: total 20 chars of PushID64},
                FSID {random 20 ID64 chars},
                FSPUSHID {timestamp and random: total 24 ID64 chars});
class function TFirebaseHelpers.CreateAutoID(IDKind: TIDKind = FBID): string;
```

The different character sets for ID64 and PushID64 consist of 64 characters, which are almost identical to Base64. Since the characters + and / cause problems in paths of both databases, these characters are replaced by _ and -. For PushID64 only the order of the characters is different, so that they are identical to the Post and Push operation of the Realtime DB.
```pascal
cID64 = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789_-';
// Base64 with exception of the last two chars '_' and '-' are not real Base64
// because '+' and '/' causes troubles in IDs
cPushID64 = '-0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ_abcdefghijklmnopqrstuvwxyz';
// This notification is used in the Realtime DB for Post and Push operation
```
For _FBID_ and _FSID_:
```pascal
class function TFirebaseHelpers.ConvertGUIDtoID64(Guid: TGuid): string;
class function TFirebaseHelpers.ConvertID64toGUID(const FBID: string): TGuid;
```
> [!WARNING]
> Since version 1.6.4.616 _FBID_ is renamed to _ID64_. You must therefore change the names _ConvertGUIDtoFBID_ to _ConvertGUIDtoID64_ and _ConvertFBIDtoGUID_ to _ConvertID64toGUID_.

For _PUSHID_:
```pascal
class function TFirebaseHelpers.ConvertTimeStampAndRandomPatternToPUSHID(timestamp: TDateTime;
  Random: TBytes; TimeIsUTC: boolean = false): string;
class function TFirebaseHelpers.DecodeTimeStampFromPUSHID(const PUSHID: string;
  ConvertToLocalTime: boolean = true): TDateTime;
```
For _FSPUSHID_:
```pascal
class function ConvertTimeStampAndRandomPatternToID64(timestamp: TDateTime;
  Random: TBytes; TimeIsUTC: boolean = false): string;
class function DecodeTimeStampFromID64(const FSPUSHID: string;
  ConvertToLocalTime: boolean = true): TDateTime;
```
> [!WARNING]
> Since version 1.6.4.616 _Base64_ is renamed to _ID64_. You must therefore change the names _ConvertTimeStampAndRandomPatternToBase64_ to _ConvertTimeStampAndRandomPatternToID64_ and _DecodeTimeStampFromBase64_ to _DecodeTimeStampFromID64_.

#### File

The following two functions are used to download a file from Cloud Storage, for example. The first works asynchronously by calling a callback function after the download for use in GUI applications. The second synchronous function performs the download blocking and is suitable for use from a background thread or a service or console application.
```pascal
class procedure TFirebaseHelpers.SimpleDownload(const DownloadUrl: string; Stream: TStream;
  OnSuccess: TOnSimpleDownloadSuccess;
  OnError: TOnSimpleDownloadError = nil);
class procedure TFirebaseHelpers.SimpleDownloadSynchronous(const DownloadUrl: string;
  Stream: TStream);
```
The following function derives the file extension from the content type.
```pascal
class function TFirebaseHelpers.ContentTypeToFileExt(const ContentType: string): string;
```
The following function determines the ContentType from a downloaded stream.
```pascal
class function TFirebaseHelpers.ImageStreamToContentType(Stream: TStream): TRESTContentType;
```
#### EMail

Checks whether the entered e-mail contains a valid address format without checking whether the address really exists. For this purpose, the Auth Service contains the SendEmailVerification function, which sends an e-mail with a confirmation link.   
```pascal
class function TFirebaseHelpers.IsEMailAdress(const EMail: string): boolean;
```
Firebase _Authentication_ service offers an optional and configurable password policy. This can be found in the Firebase Console under _Authentication_ in the _Settings_ tab under _Password Policy_. The following function enables a application-side check analogous to the settings in the console.
```pascal
type
  TPasswordPolicyItem = (RequireUpperCase, RequireLowerCase, RequireSpecialChar, RequireNumericChar);
  TPasswordPolicy = set of TPasswordPolicyItem;

class function IsPasswordPolicyFulfilled(const Password: string; Policy: TPasswordPolicy = [];
  MinPasswordLength: integer = 6; MaxPasswordLength: integer = 4096): boolean;
```
#### Application

Depending on the platform, Log enables the output of debug information to the console or DebugView for Windows. This function is used both within the library and can also be used in the application.
```pascal
class procedure TFirebaseHelpers.Log(msg: string);
class procedure TFirebaseHelpers.LogFmt(msg: string; const Args: array of const);
```
Simple check to proof if the application is terminated now.
```pascal
class function TFirebaseHelpers.AppIsTerminated: boolean;
```
For GUI Frameworks call Application.ProcessMessages and Sleep. For Console Application call simple Sleep.
```pascal
class procedure TFirebaseHelpers.SleepAndMessageLoop(SleepInMs: cardinal);
```
Check, if we are currently called from the main thread.
```pascal
class function TFirebaseHelpers.IsMainThread: boolean;
```
Get a string with the build configuration and platfrom.
```pascal
class function TFirebaseHelpers.GetConfigAndPlatform: string;
class function TFirebaseHelpers.GetPlatform: string;
```
The following function can be used to start the standard Internet browser with a desired URL. This works in different ways on Windows and Posix-based systems.
```pascal
class function OpenURLinkInBrowser(const URL: string): boolean;
``` 
#### ML helpers

Returns a language name in englsih from the language code used in ML Vision:
```pascal
class function TFirebaseHelpers.GetLanguageInEnglishFromCode(const Code: string): string;
```