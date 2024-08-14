### Interface _TFirebaseHelpers_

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

#### Array of String 

    class function ArrStrToCommaStr(Arr: array of string): string;
    class function ArrStrToQuotedCommaStr(Arr: array of string): string;

#### Auto ID 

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

    class procedure SimpleDownload(const DownloadUrl: string; Stream: TStream;
      OnSuccess: TOnSimpleDownloadSuccess;
      OnError: TOnSimpleDownloadError = nil);
    class procedure SimpleDownloadSynchronous(const DownloadUrl: string;
      Stream: TStream);
    class function ContentTypeToFileExt(const ContentType: string): string;
    class function ImageStreamToContentType(Stream: TStream): TRESTContentType;

#### EMail

    class function IsEMailAdress(const EMail: string): boolean;

#### Application

    class procedure Log(msg: string);
    class procedure LogFmt(msg: string; const Args: array of const);
    class function AppIsTerminated: boolean;
    class procedure SleepAndMessageLoop(SleepInMs: cardinal);
    class function IsMainThread: boolean;
    class function GetConfigAndPlatform: string;
    class function GetPlatform: string;
 