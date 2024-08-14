### Class _TFirebaseHelpers_

This class offers many helper class functions for different topics.
These functions are used internally by libray, but also help a lot when using the library. 
Only functions that are useful when using the library are described here.

#### Time Conversion 

    class function CodeRFC3339DateTime(DateTimeStamp: TDateTime): string;
    class function DecodeRFC3339DateTime(DateTimeStamp: string): TDateTime;

    class function ConvertTimeStampToUTCDateTime(TimeStamp: Int64): TDateTime;

    class function ConvertRFC5322ToUTCDateTime(DateTime: string): TDateTime;
    class function ConvertRFC5322ToLocalDateTime(DateTime: string): TDateTime;

    class function ConvertTimeStampToLocalDateTime(Timestamp: Int64): TDateTime;
    class function ConvertToLocalDateTime(DateTimeStampUTC: TDateTime): TDateTime;
    class function ConvertToUTCDateTime(DateTimeStampLocal: TDateTime): TDateTime;

Application in Realtime Database: 

    var ServerTime: TDateTime;
    ServerTime := TFirebaseHelpers.ConvertTimeStampToLocalDateTime(
      (IRealTimeDB.GetServerVariablesSynchronous(cServerVariableTimeStamp, [])).as TJSONNumber).AsInt64);

#### Array of String 

    class function ArrStrToCommaStr(Arr: array of string): string;
    class function ArrStrToQuotedCommaStr(Arr: array of string): string;

#### Auto ID 

To create an ID on the client side, the CreateAutoID function can be called up. There are different types of IDs for the two databases RTDB (FBID, PUSHID) and Firestore (FSID, FSPUSHID) and different purposes with and without TimeStamp integration. TimeStamp based IDs allow alphabetical sorting according to the most recent ID. 

    type TIDKind = (FBID {random 22 Chars},
                    PUSHID {timestamp and random: total 20 Chars},
                    FSID {random 20 Chars},
                    FSPUSHID {timestamp and random: total 24 Chars});
    class function CreateAutoID(IDKind: TIDKind = FBID): string;
    class function ConvertGUIDtoFBID(Guid: TGuid): string;
    class function ConvertFBIDtoGUID(const FBID: string): TGuid;
    class function ConvertTimeStampAndRandomPatternToPUSHID(timestamp: TDateTime;
      Random: TBytes; TimeIsUTC: boolean = false): string;
    class function DecodeTimeStampFromPUSHID(const PUSHID: string;
      ConvertToLocalTime: boolean = true): TDateTime;


#### File

The following two functions are used to download a file from Cloud Storage, for example. The first works asynchronously by calling a callback function after the download for use in GUI applications. The second synchronous function performs the download blocking and is suitable for use from a background thread or a service or console application.

    class procedure SimpleDownload(const DownloadUrl: string; Stream: TStream;
      OnSuccess: TOnSimpleDownloadSuccess;
      OnError: TOnSimpleDownloadError = nil);
    class procedure SimpleDownloadSynchronous(const DownloadUrl: string;
      Stream: TStream);

The following function derives the file extension from the content type.

    class function ContentTypeToFileExt(const ContentType: string): string;

The following function determines the ContentType from a downloaded stream.

    class function ImageStreamToContentType(Stream: TStream): TRESTContentType;

#### EMail

Checks whether the entered e-mail contains a valid address format without checking whether the address really exists. For this purpose, the Auth Service contains the SendEmailVerification function, which sends an e-mail with a confirmation link.   

    class function IsEMailAdress(const EMail: string): boolean;

#### Application

Depending on the platform, Log enables the output of debug information to the console or DebugView for Windows. This function is used both within the library and can also be used in the application.

    class procedure Log(msg: string);
    class procedure LogFmt(msg: string; const Args: array of const);

Simple check to proof if the application is terminated now.

    class function AppIsTerminated: boolean;

For GUI Frameworks call Application.ProcessMessages and Sleep. For Console Application call simple Sleep.

    class procedure SleepAndMessageLoop(SleepInMs: cardinal);

Check, if we are currently called from the main thread.

    class function IsMainThread: boolean;

Get a string with the build configuration and platfrom.

    class function GetConfigAndPlatform: string;
    class function GetPlatform: string;
 
#### ML helpers

Returns a language name in englsih from the language code used in ML Vision:

    class function GetLanguageInEnglishFromCode(const Code: string): string;
