# FB4D Interface Reference

This document describes all **FB4D** class interfaces locatable in the unit _FB4D.Interfaces_. To simplify the interface description the synchronous method call will be described only. The asynchronous method requires the same parameters together with two call back methods for success and failure situation. Keep in mind that for asynchronous calls the caller class must be alive as long the call is ongoing.

## Interface for Firebase Configuration and Class Factory

The interface _IFirebaseConfiguration_ provides an easy way to access all other interfaces of _FB4D_. It contains a class factory to store the instances of the interface to authentication, both databases, the storage, the Firebase functions, and the VisionML. 
```pascal
  IFirebaseConfiguration = interface(IInterface)
    function ProjectID: string;
    function Auth: IFirebaseAuthentication;
    function RealTimeDB: IRealTimeDB;
    function Database(const DatabaseID: string = cDefaultDatabaseID): IFirestoreDatabase;
    function Storage: IFirebaseStorage;
    function Functions: IFirebaseFunctions;
    function VisionML: IVisionML;
    procedure SetBucket(const Bucket: string);
  end;
```
Because all instances are returned as interfaces, Auto Reference Counting (ARC) is used, where you do not have to release any instances yourself.

There are two ways to create an instance of the class _TFirebaseConfiguration_: Either you pass all credentials of the firebase project as parameters or you let parse the google-services JSON file to retrieve these parameters at application run time.

```pascal
constructor TFirebaseConfiguration.Create(const ApiKey, ProjectID: string;
  const Bucket: string = ''; const FirebaseURL: string = ''; 
  const ServerRegion: string = cRegionUSCent1); overload;
```
If the bucket for the storage is not yet known when the config class is created, for example, because this information is still being requested by the user, the bucket can still be provided with the following method before the first access to the storage takes place. 

```pascal
procedure SetBucket(const Bucket: string);
```
If the Firebase URL is not yet known when the config class is created, this URL can still be provided with the following method before the first access to the RealTimeDB takes place. 

```pascal
procedure SetFirebaseURL(const FirebaseURL: string);
```
Before the first use of functions, you can define the region of the _Firebase Function Server_ in case you do not use servers in Iowa.

```pascal
procedure SetServerRegion(const ServerRegion: string);
```
The following server locations are predefined in constants:

```pascal
const
  cRegionUSCent1 = 'us-central1';             // Iowa
  cRegionUSEast1 = 'us-east1';                // South Carolina
  cRegionUSEast4 = 'us-east4';                // Nothern Virginia
  cRegionUSWest2 = 'us-west2';                // Los Angeles
  cRegionUSWest3 = 'us-west3';                // Salt Lake City
  cRegionUSWest4 = 'us-west4';                // Las Vegas
  cRegionUSNoEa1 = 'northamerica-northeast1'; // Montreal
  cRegionUSSoEa1 = 'southamerica-east1';      // Sao Paulo
  cRegionEUWest1 = 'europe-west1';            // Belgium
  cRegionEUWest2 = 'europe-west2';            // London
  cRegionEUWest3 = 'europe-west3';            // Frankfurt
  cRegionEUWest6 = 'europe-west6';            // Zürich
  cRegionEUCent2 = 'europe-central2';         // Warsaw
  cRegionAUSoEa1 = 'australia-southeast1';    // Sydney
  cRegionASEast1 = 'asia-east1';              // Taiwan
  cRegionASEast2 = 'asia-east2';              // Hong Kong
  cRegionASNoEa1 = 'asia-northeast1';         // Tokyo
  cRegionASNoEa2 = 'asia-northeast2';         // Osaka
  cRegionASSout1 = 'asia-south1';             // Mumbai
  cRegionASSoEa1 = 'asia-southeast1';         // Singapore
  cRegionASSoEa2 = 'asia-southeast2';         // Jakarta
  cRegionASSoEa3 = 'asia-southeast3';         // Seoul
```

The first constructor requires all secrets of the Firebase project as _ApiKey_ and _ProjectID_ and when using the Storage and the storage _Bucket_ and accessing the Firebase RT-DB the _FirebaseURL_ as parameters.

```pascal
constructor Create(const GoogleServicesFile: string); overload;
```
The second constructor parses the google-services.json file that shall be loaded from the Firebase Console after adding an App to the project settings.
If you need to configure another server region than the default one (us-central1) for Firebase Function call `SetServerRegion` as this information is unfortunately not in the service file.

The following class function returns the library version number.
```pascal
class function TFirebaseConfiguration.GetLibVersionInfo: string;
```

The following class function returns the library license information.
```pascal
class function TFirebaseConfiguration.GetLibLicenseInfo: string;
```

## Helper Classes 

The unit FB4D.Helpers offers important helper functions in different classes and class helpers.

[Class _TFirebaseHelpers_](FB4D-Reference-TFirebaseHelpers)

[Class _TFirestorePath_](FB4D-Reference-TFirestorePath)

[Class Helper _TJSONHelpers_](FB4D-Reference-TJSONHelpers)

[Class Helper _TQueryParamsHelper_](FB4D-Reference-TQueryParamsHelper)

## Interfaces for Firebase Authentication

In most applications, you will not call any other _Firebase services_ until you have received an authentication token using the _Firebase Authentication Service_. For a quick and dirty application (e.g. _RTDB_SimpleReadWrite_ of the _FB4D Sample Projects_), you can also use a service without such an authentication token. In this case, however, you must disable all access rules for _Firebase_.
 
[Interface _IFirebaseAuthentication_](FB4D-Reference-IFirebaseAuthentication)

[Interface _IFirebaseUser_](FB4D-Reference-IFirebaseUser)

[Interface _ITokenJWT_](FB4D-Reference-ITokenJWT)

Another good source of inspiration is the [GUI Pattern to integrate a self-registration workflow for e-mail and password authorization](Self-Registration-Workflow).

## Interfaces for Real-Time Database 

The _Firebase Real-Time Database_ is a NoSQL cloud database for store and synchronize data between multiple client applications. The data is stored as a large JSON tree. Applications can register an event handler to monitor all changes in and under a JSON node.  

[Interface _IRealTimeDB_](FB4D-Reference-IRealTimeDB)

[Interface _IFirebaseEvent_](FB4D-Reference-IFirebaseEvent)

## Interfaces for Firestore Database

The _Firestore Database_ is newer than the _Realtime Database_ and better scalable and more flexible. It allows queries comparable to SQL databases. The _Firestore_ offers the possibility to listen to changes in documents and collections without polling the database. 

[Interface _IFirestoreDatabase_](FB4D-Reference-IFirestoreDatabase)

[Interface _IStructuredQuery_](FB4D-Reference-IStructuredQuery)

[Interface _IQueryFilter_](FB4D-Reference-IQueryFilter)

[Interface _IFirestoreDocument_](FB4D-Reference-IFirestoreDocument)

[Interface _IFirestoreDocuments_](FB4D-Reference-IFirestoreDocuments)

## Interface for Firebase Storage

The _Firebase Storage_ stores any kind of files in a directory structure. For more information about the Firebase Storage read first the [Google Cloud Storage Documentation](https://cloud.google.com/storage).

[Interface _IFirebaseStorage_](FB4D-Reference-IFirebaseStorage)

[Interface _IStorageObject_](FB4D-Reference-IStorageObject)

## Interface for Firebase Functions

The _Firebase Cloud Functions_ lets you automatically run backend-code called from your application. 

[Interface _IFirebaseFunctions_](FB4D-Reference-IFirebaseFunctions)

## Interface for Vision ML

The _Vision ML_ offers functions based on machine learning for image recognition and interpretation.

[Interface _IVisionML_](FB4D-Reference-IVisionML)

## Interface for Gemini AI
This interface provides machine-generated text capabilities based on the Gemini AI API.

[Interface _IGeminiAI_](FB4D-Reference-IGeminiAI)

The results of the AI are returned in the _IGeminiAIResponse_ interface.

[Interface _IGeminiAIResponse_](FB4D-Reference-IGeminiAIResponse)

For more complex questions to the AI with attached media files or model parameters 
the _IGeminiAIRequest_ interface is used.

[Interface _IGeminiAIRequest_](FB4D-Reference-IGeminiAIRequest)

[Interface _IGeminiSchema_](FB4D-Reference-IGeminiSchema)

## Interfaces for access the Firebase REST API 

The following two interfaces are normally used internally in the library only.

[Interface _IFirebaseRequest_](FB4D-Reference-IFirebaseRequest)

[Interface _IFirebaseResponse_](FB4D-Reference-IFirebaseResponse)
