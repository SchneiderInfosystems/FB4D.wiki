For your first steps with the _Firebase for Delphi Library_ this document contains the necessary information.

## Be familiar with Firebase

For a quick introduction, we recommend this video, which was first shown at the “Dev Days of Summer 24” by Embarcadero. It gives a good overview of the library within 45 minutes.

Video about [Connect the Firestore Cloud database and other Firebase services from Delphi applications using the FB4D open-source library](https://www.youtube.com/watch?v=evuxBToo--Q).

The Firebase documentation from _Google_ is also recommended:
https://firebase.google.com/docs.

Before you can use this library, you need your _Firebase_ project. For this purpose create a test project in the _Firebase Console_ at
https://console.firebase.google.com.
For a quick overview to create your first _Firebase_ project, check also this [video](https://www.youtube.com/watch?v=7JsT_63uIUc).

To access of the _Firebase REST API_ you need your **Project ID** and the **Web API Key** from the project settings. You get this information from the _Firebase Console_ from _Settings/General/Your Project_.

> [!TIP]
> If the **Web API Key** is not yet available in the project settings, an authentication method must first be selected and the "Users and authorizations" tab must be displayed once under project settings so that the WebAPI key is created.    

### Setup Authentication Methods

To allow users to access the _Firebase_ cloud database securely, you must first set up the authentication methods.
To do this, set up in the _Firebase Console_ in the area of _Authentication_ the _Sign-in method_. The current version of the library *FB4D* supports the following sign-in providers:

* Email/Password
* Anonymous
* Google Account

Before you can use the _Firebase Authentication Service_, you must activate one or more the following authentication providers in the _Firebase Console_:

![Firebase Console](https://github.com/SchneiderInfosystems/FB4D/wiki/FBConsole_AuthProviders.png)

For the first tests in the next chapter enable at least the Email/Password provider in the _Firebase Console_. 

> [!TIP]
> Since version 1.6 of _FB4D_, you can access both database (RTDB and Firestore), the storage and the ML Kit without using the authentication.
> This may be a good idea for a quick test. Just keep in mind that your data will be freely accessible. The project ID does not protect against unauthorized access, as it is far too short and easy to access.

## Start with the Delphi Project DemoFB4D

This chapter describes the functionalities of the tab **Authentication** but first, you have to build the application and install the OpenSSL library. For a quick overview of the **Authentication**, check also this [video _Authentication Demo_](https://www.youtube.com/watch?v=jnbWRkrzxQg).
 
### Clone the GIT Repository

After cloning the git hub repository you have to initialize the JOSE submodule.

For this purpose you can use the following git bash commands:
```bash
$ git clone https://github.com/SchneiderInfosystems/FB4D.git
$ cd FB4D
$ git submodule update --init --recursive
```

When using TortoiseGit, only the Recursive flag needs to be set so that the submodules are also cloned at the same time.

![Git clone by TortoiseGit](https://github.com/SchneiderInfosystems/FB4D/wiki/GitCloneByTortoiseGit.png)

For a quick overview of starting with the _FB4D_, check also this [video _Clone FB4D from GitHub_](https://www.youtube.com/watch?v=atOf_2z7s2w).

## Build the Application DemoFB4B.exe

Open the project _Samples/Intro/DemoFB4D.dproj_ in your Delphi IDE. As a default, the project will be built as a _Windows 64_ application in the _Debug_ configuration. 

### Install OpenSSL / Crypto Providers

The FB4D library uses the _delphi-jose-jwt_ submodule (v4.3.0+) for JWT token analysis. You do not need to use this option as long as you do not need to evaluate or verify the Firebase Authorization Token. For this purpose, the usage of JOSE is controlled by the conditional compiler switch `TOKENJWT`.

Since _delphi-jose-jwt_ v4.1.0+, all cryptographic operations go through a pluggable provider architecture (`TJOSEProviders`, documented in `submodules/delphi-jose-jwt/Docs/providers.md`):
* **Default (`JOSE.Providers.Default`)**: Uses OpenSSL **1.0.2** through Indy (registered automatically on non-iOS platforms).
* **TaurusTLS (`JOSE.Providers.TaurusTLS`)**: Uses OpenSSL **1.1.x, 3.x, or 4.x** via [TaurusTLS](https://github.com/JPeterMugaas/TaurusTLS) (`TJOSETaurusTLSProviders.Register;`). Recommended on Linux64 or new projects that must avoid OpenSSL 1.0.2.
* **CryptoLib4Pascal (`JOSE.Providers.CryptoLib`)**: Pure-Pascal stack requiring **no native OpenSSL libraries** on any platform (`TJOSECryptoLibProviders.Register;`). Recommended for **iOS** and optional on **Android** or single-file desktop deployments. Requires [CryptoLib4Pascal](https://github.com/Xor-el/CryptoLib4Pascal), [HashLib4Pascal](https://github.com/Xor-el/HashLib4Pascal), and [SimpleBaseLib4Pascal](https://github.com/Xor-el/SimpleBaseLib4Pascal).

For additional details about OpenSSL in Delphi see the [Embarcadero Doc Wiki](https://docwiki.embarcadero.com/RADStudio/Athens/en/OpenSSL).

#### Win32 Platform
For the default OpenSSL 1.0.2 stack, download **libeay32.dll** and **ssleay32.dll** (32-bit) from [OpenSSL-Binaries](https://github.com/IndySockets/OpenSSL-Binaries) and copy both files into `FB4D\Samples\Intro\Win32\Debug` or `Release` (or use `TaurusTLS` with OpenSSL 3.x or `CryptoLib4Pascal` with no DLLs).

#### Win64 Platform
For the default OpenSSL 1.0.2 stack, download **libeay32.dll** and **ssleay32.dll** (64-bit) from [OpenSSL-Binaries](https://github.com/IndySockets/OpenSSL-Binaries) and copy both files into `FB4D\Samples\Intro\Win64\Debug` or `Release` (or use `TaurusTLS` / `CryptoLib4Pascal`).

#### MacOS64 Platform
Since macOS _Catalina_, the preinstalled OpenSSL version no longer matches Indy's default OpenSSL 1.0.2 binding. You can either deploy code-signed `libcrypto.dylib` and `libssl.dylib` (OpenSSL 1.0.2, see [KastriFree](https://github.com/DelphiWorlds/KastriFree/tree/master/Lib/OpenSSL/1.0.2s/macOS)), or switch to `TaurusTLS` (OpenSSL 3.x) or pure-Pascal `CryptoLib4Pascal` (no dylibs required). If support is needed for macOS code signing, contact me via the [support page](./Sponsorships-and-Support-Request-for-FB4D).

#### Linux64 Platform
Modern Linux distributions ship OpenSSL 3.x only. Either deploy OpenSSL 1.0.2 (`libcrypto.so` / `libssl.so`) alongside your app, or switch to `TaurusTLS` (`JOSE.Providers.TaurusTLS`) to use the system's OpenSSL 3.x, or use pure-Pascal `CryptoLib4Pascal`.

#### Android32/64 Platform
The default stack works with OpenSSL `.so` libraries deployed for Android, or you can use pure-Pascal `CryptoLib4Pascal` (`TJOSECryptoLibProviders.Register;`) with no native libraries required.

#### iOS Platform (`iOSDevice64` / `iOSSimARM64`)
On iOS, the default Indy/OpenSSL provider stack is compiled out (`{$UNDEF INDY_OPENSSL}` in `Source\JOSE.inc`), but **RSA, ECDSA, and X.509 certificate verification remain available** when registering the pure-Pascal `CryptoLib4Pascal` provider stack at startup (before any thread uses `TokenJWT`):

```pascal
{$IF DEFINED(TOKENJWT) AND DEFINED(IOS)}
uses
  JOSE.Providers.CryptoLib; // located in submodules\delphi-jose-jwt\Source\Common

begin
  TJOSECryptoLibProviders.Register;
  ...
{$ENDIF}
```

Run `Scripts\BuildCryptoLib.bat` once for each target platform and configuration (for example `Scripts\BuildCryptoLib.bat 37.0 iOSDevice64 Debug` or `Scripts\BuildCryptoLib.bat 37.0 Win64 Debug`). This precompiles the three submodules `SimpleBaseLib4Pascal`, `HashLib4Pascal`, and `CryptoLib4Pascal` into a single flat DCU folder under `submodules\_build\CryptoLib\<Platform>\<Config>`. Add that folder to your project's search path and add `submodules\delphi-jose-jwt\Source\Common\JOSE.Providers.CryptoLib.pas` to your project. No static `libcrypto.a` / `libssl.a` libraries are required for JWT verification. Leave `TCryptoLibConfig.Pkcs1.StrictDigestInfo` at its default value (`True`).

> [!NOTE]
> The automated test suite of _delphi-jose-jwt_ runs on Win32, Win64, and Linux64 only, and FB4D has verified the pure-Pascal `CryptoLib4Pascal` path end-to-end against Firebase ID tokens on Win32 without OpenSSL DLLs. Always run a smoke test of `TokenJWT.VerifySignature` and `TokenJWT.VerifyClaims` on your target iOS/Android device or simulator.

### Start the Application 

Firstly, enter your **Project ID** and the **Web API Key** of your _Firebase_ project in the edit fields at the top bar of the **DemoFB4D** application.

For this purpose start the application and press in the tool bar on _Open Firebase Console_ [1] in order to create a new Firebase project or to open an existing. 

![Toolbar in the demo app](https://github.com/SchneiderInfosystems/FB4D/wiki/ToolbarDemoApp.png)

Copy the _project ID_ from the _Firebase Console_ and press in the demo app on _Firebase Project Settings_ [2] to access the edit fields of the project settings. Paste the value into the corresponding edit field and repeat this step for the Web API key in the same way.

![Project Settings in expanded tool bar](https://github.com/SchneiderInfosystems/FB4D/wiki/ToolbarExpandedDemoApp.png)

After entering the project settings, you can collapse the toolbar again by clicking a second time on the Firebase Project Settings [3] and select a service area in the control tab below. By clicking [4] you can quickly switch to the Firebase Console for this service. Click on 4 to display this wiki in the browser.

### Register your first User

You can either register your first user in the _Firebase Console_ (_Authentication/Users_) or you can do this step within the **DemoFB4D** application. 
Afterward, enter an email address into the field **User Email Address** and write a new constructed password with a size of at least 6 characters into the field **Password**. The button **Sign-up New User** sends both information via the _REST API_ to the _Firebase Authentication_ interface. As a result, you get the data of the new created _Firebase_ user back. In the field **UID** you get the new created _Firebase User ID_. The **Token** field contains a crypto string of 872 length which expires in an hour after fetching. The memo field in the tab **Information** contains all returned details of the new user. The information in **JWT.Header** and **JWT.Claims** are obtained from the decryption of the **Token**. 

It is recommended to keep the _Firebase Console_ open while you do your first steps because you should see the newly created user in the table _Authentication/Users_ after pressing the reload button.

### Second run of the Application ###

In a second run of the **DemoFB4D** application, you can sign-in with the previously created user by pressing the button **Login**. For your convenience the test application stores your credentials in clear text (unsafe) together with other settings like the project ID and the web API key in the ini-file _C:\Users\\\<UserName>\AppData\Roaming\DemoFB4D.ini_. Store never the credentials in clear text in a real application and never encrypt a customer password in an application. Use for this purpose the platform crypto services. Keep also your project ID and the web API key confidential and use strong encryption for such data.

The button **Reset Password** advises _Firebase_ to send an email to the entered email address to renew the password by a _Google_ service.

The button **User Data** retrieves detailed information of the signed-in user (e.g. the photo URL). On the tab **Change User Profile**, you can enter and edit additional user information like _Display Name_ and _Photo URL_ or you can change the email address of a registered user or change the password.

If you have enabled the sign-in method _Anonymous_ in the _Firebase Console_ you can log in without credentials for application without sensitive personal data. For this purpose delete the content of the field **User EMail Address** and the **Login** button changes automatically to **Anonymous Login**.
Please note that with the anonymous authentication, the UserID changes every time you log in. That means that the UserID can not be linked to a device for storing persistent data. The idea of ??Anonymous Authentication is that a user can start the application without entered an email address nevertheless to use the first simple functions of your applications. If the user decides later to remain his entered data for future use your application can offer a function to convert the account to a persistent account with the email of the user and a password. For this purpose, the button **Link EMail/Pwd** allows upgrading the user account after login as anonymous.

We will look at the other functions of _Authentication_ later. In particular, the use of login via _Google Account_ still requires more preparation.
[See also here.](Authentication-by-Google-Account)

## The First Steps in the Real-Time Database

The description assumes that your real-time database is empty and the access rules for write and read are unrestricted. This is always the case for a new created _Firebase_ project. Data in the _Firebase Realtime Database_ is stored as JSON objects. For more information see [Firebase Documentation: Structure Your Database](https://firebase.google.com/docs/database/web/structure-data).

### Write your first JSON Node

In the tab **Real-Time DB**, the field **Database Path** addresses the top node for all operations on this tab. The path delimiter / can be used as usual for nested structures.

Before you can write the first JSON node change to subtab **Put**. Enter a first key-value pair by filling the field **Key** and **Value** and press **Add or Update Node**. Secondly, press the button **Put Node Synchronous** to store this JSON node into the database. Check the written node in the _Firebase Console_ in the section database. After selecting the **Real-Time Database** you should see the first tree for the stored _TestNode_.

Now add a subnode by changing the **Database Path** to _TestNode/2nd Node_ and press the button **Clear Node** and enter a fresh node. Change the content in the fields **Key** and **Value** and press **Add or Update Node**. To store this subnode press again **Put Node Synchronous** or **Put Node Asynchronous**. For more information see also 
[Synchronous vs Asynchronous Method Calls](Fundamental-principles-in-FB4D-and-Firebase#synchronous-vs-asynchronous-method-calls).

Now the _Firebase Console_ shows the nested JSON nodes.

### Read the written Nodes by using the Get Method

On the tab **Get** press the button **Get Synchronous** 3 times by changing the database path. For the path _TestNode/2nd Node_, you get just a key-value pair. For the upper path _TestNode_, you shall receive two key-value pairs: The first key _2nd Node_ has as value a JSON object for the subnode while the second key contains your first entered node. For the root database path (empty path) you will get one JSON object with the nested structure.

### Delete Nodes by using the Delete Method

Use the **Delete Synchronous** button on the tab **Delete** for the database path _TestNode/2nd Node_ and inspect in the _Firebase Console_ the result. To delete the entire content of the real-time database, you can use an empty database path field.

### Patch a Node

The put method does not allow to change the content of the value of a node that contains sub-nodes without lost of the sub-nodes. For this purpose, the method patch can be used. The tab **Patch** allows testing this method. 

Prepare your database as follow:

![Test Node](https://github.com/SchneiderInfosystems/FB4D/wiki/TestNode.png)

Now you can change the content of the _TestKey_ in the database path _TestNode_ by using the patch method without losing the sub-node _2nd Node_.

### Post a Node

The post method is comparable to an auto-increment index in relational databases. It creates a subnode with a unique ID.
To test this method on the tab **Post** enter a key and value and press the button **Post Synchronous**. Before pressing this button a second time change the value for other data. The _Firebase Console_ or the _get_ method shows the resulting structure.

### Get Server Timestamp

With this method, a server variable (the server timestamp which is number as Unix formatted timestamp) can be written into a node of the given database path. As a result, the server time will be returned. 

Hint: If you need the server time without writing it into the database you can use the GetServerTime method of the interface IFirebaseResponse.  

### Listen to Changes in the Real-Time Database

The tab **Scan Real-Time DB Event** allows installing a listener for a database path. For this purpose, a REST API long-running call will be used which prevents expensive polling of the real-time database. 

The button **Notify Event Handler** installs a handler and the button **Stop Event Handler** stops again the listing. For more details about the method StopListening of the interface _IFirebaseEvent_ see the description in the interface reference.

### Security in Firebase: Setup the Access Rules 

To limit read and write access to nodes in the real-time database, you need to understand the concept of _Firebase Access Rules_. For a good starting point, see the _Firebase Documentation_: 
[firebase.google.com/docs/database/security](https://firebase.google.com/docs/database/security/?authuser=0)

A typical system requirement would be to restrict access to nodes based on the logged-in user ID. This solution is recommended and explained in the second sample project _CloudClipboard_. Before you can run this project, you must set up the access rules for your _Real-time Database_ in the _Firebase Console_. 

Each user writes and reads his node underneath the root node by using a path that includes the own user ID (_uid_). E.g. for the project _CloudClipboard_ the path for the user nodes is `/cb/<$uid>` by using the following rules:

```JS
{
  "rules": {
    "cb": {
       "$uid": {
         ".read": "(auth != null) && (auth.uid == $uid)",
         ".write": "(auth != null) && (auth.uid == $uid)" 
      }
    }
  }
}
```

These rules match the following _Firebase Realtime Database_ structure:

![Data structure of CloudClipboard project](https://github.com/SchneiderInfosystems/FB4D/wiki/ClipBoardStructure.png)

For more details see also [CloudClipboard/MainFmx.pas](https://github.com/SchneiderInfosystems/FB4D/blob/master/Samples/CloudClipboard/MainFmx.pas).

## First steps with the _Firestore Database_

The newer _Firestore Database_ allows queries comparable to _SQL_ databases. Also for the Firestore Database, there is a listener, which notifies your application in case of changed documents or collection. A good introduction to this possibility is given in the sample application [Firestore Chat](https://github.com/SchneiderInfosystems/FB4D/wiki/Firestore-Chat-Application). 

For a quick overview of using the _Firestore_ in the _Intro Sample Application_, check also this [video _Firestore Demo_](https://www.youtube.com/watch?v=jnbWRkrzxQg)

With the help of the **DemoFB4D** application, you can start your first steps with _Firestore_. It is also recommended to inspect a Firebase console parallel to your first steps in _Firestore_. After the sign-in change to the tab _Firestore_, enter a collection name in the edit field (e.g. Test) while you can let the document ID field empty. After clicking the button _Create Document_ you should see the first instance of a document in the collection _Test_. This document is addressed by an automatically created document ID which you find now in the edit field. The document itself is empty but contains some attributes like creation date and time and document ID. If you fill in an ID into the document ID field either a new document will be created (if the ID does not exist before) or an existing document will be overwritten. 

In a second step, you can add a field into this document by clicking the button _Insert/Update Doc_ while you leave the combo box on option _Simple Document_.

![The first document created with DemoFB4D viewed in the Firebase Console](https://github.com/SchneiderInfosystems/FB4D/wiki/FirestoreDemo.png)

As next change the combo box to the option _Complex Document_ and click the button _Insert/Update Doc_ again. Inspect in the console the same document again. It contains now all field types of the _Firestore_ and some nested structures.

![The updated document creates a more complex document that contains all field types of the Firestore](https://github.com/SchneiderInfosystems/FB4D/wiki/ComplexDocInFirestore.png)

### List documents of a collection

The Get Document function allows not only the retrieval of a single document but the retrieval of all documents in a collection. For do this, the input field Document must be left empty before the Get Document button is pressed. 

The _Firestore_ limits the resulting number to 20 documents by default. The query parameter allows you to adjust the page size e.g. 50 to documents:

`TQueryParams.CreateQueryParams.AddPageSize(50)`

For larger collections, you can repeatedly call `IFirestoreDatabase.Get` by overtaking the `PageToken` from the last `Get` in order to fetch the next series (page) of documents. If the property `IFirestoreDocuments.MorePagesToLoad` becomes false, you have fetched all documents.

`Query := TQueryParams.CreateQueryParams.AddPageToken(LastDocs.PageToken)`

In the Firebase Lib Demo app, the check box _Get next page_ is shown as long there are more pages to load. To fetch the documents on the next page, press the _Get Document_ button again.

![List documents of an entire collection](https://github.com/SchneiderInfosystems/FB4D/wiki/FirestoreListDocuments.png)

To understand the read access to documents it is recommended to inspect the method `TfmxFirebaseDemo.ShowDocument(Doc: IFirestoreDocument)` which is called too when clicking on the button _Get Document_. This method calls recursively the sub-function `GetFieldVal` to print nested structured data like arrays and maps.

### Change parts of a document
 
In cases, only one field or few fields of a larger document shall be mutated the button and its underlying method `Patch Document` is the right approach for this task. In the end, you can delete the entire document again by the click on the button _Delete Document_.   

### Run Query

The _Firestore Database_ offers a structured query that is comparable to an SQL-Select statement with the _RunQuery_ method. Before you can start the _Run Query_ demonstration you need some structured data in a collection. For this purpose, a 3rd option was added in the combo box _Docs for Run Query_. For playing with the query you firstly need to enter several documents (acts as records) into a collection (acts as a table). For this purpose add the desired collection name, select the option _Docs for Run Query_ and press several times _Create Document_ followed by _Insert/Update Doc_. In the firebase console you can see under your collection node several documents with their automatical created ID with the following document (record) structure: 

* documentCreated: Timestamp
* hint: string
* info: string
* testInt: integer (a random number between 0 and 100)

If you click on _Run Query_ you get all documents that have a `testInt` value greater than the selected value in the trackbar _Min test val_. 

The _Run Query_ demo function works also for first-level child documents. For this purpose select the option _Use Child Document_ and add again some documents. In this mode, the _Run Query_ does not longer return the entire document but a subset of the field defined in the select clause: _testInt_, _documentCreated_ and _info_.
Also, this example shows the usage of a two-level sort order (first level: _testInt_ ascending, second-level _documentCreated_ descending).
If you call this button with ticked child document the first time you will see an error from Firebase because two-level sort order execution requires an index on this collection. To create this index, you can use the delivered URL which is attached to the error message from _Firebase_.

![The Firestore requires an index on the collection to execute two-level sort orders](https://github.com/SchneiderInfosystems/FB4D/wiki/FirestoreTwoLevelOrderErrorCreateIndex.png)

Furthermore, this second _RunQuery_ demonstrates also the limit method (the result contains not more than this number of documents) and the offset method (how many documents shall be skipped before the first document is added to the result).
For testing also the methods _StartAt_ and _EndAt_ you have to uncomment some lines of code and insert real values for the _testInt_ field from your _Firestore Database_.

### Using Database Listener

The listener makes it possible to be informed about all changes in the database.
The demo application allows you to set up two destinations: 
* Target-1 is used to specify a collection to be monitored, whereby a flag is used to specify whether the subfolders should also be monitored. 
* Target-2 is used to monitor only one defined document for changes. 

![The listener is started for a monitor a collection in the Firestore](https://github.com/SchneiderInfosystems/FB4D/wiki/FirestoreListener.png)

The green status icon shows whether the listener is running and writing its messages to the log even if you are on a different tab (e.g Insert/Update). 

### Using Transactions

In a further step, it is advisable to familiarize yourself with the possibilities of the Write and Read Transaction. In the read transaction, documents from the same point in time are read. With the write transaction, several documents can be changed atomically to ensure consistency in the data. The write transaction also offers the possibility of using simple server-side decisions and calculations. Start a _Write Transaction_ and use the function _Insert/Update Doc_ for more than one document. To write the documents by commiting the transaction, press the _Commit_ button. This transaction shows how to set a time-date field with the server time when choosing the document type _Complex_. It is also possible to increment numeric fields with a value or decrement them with a negative value. Max and Min functions are also available, which allow a numeric field to be kept within definable limits.  

![The write transaction is started for atomic write access into the Firestore](https://github.com/SchneiderInfosystems/FB4D/wiki/FirestoreTransactions.png)

## First steps with the _Firebase Storage_

The _Storage_ can be used to store files in a directory structure. There is currently no possibility to query the directory structure contents. That is why an application needs to write the file references into a structure in the _Firestore_ or the _Real Time Database_ for later retrieving.

For a quick overview of using the _Storage_ in the _Intro Sample Application_, check also this [video _Storage Demo_](https://www.youtube.com/watch?v=of12G8r_Jho)
 
First, you need to enter the field _Storage Bucket_ that you received from the _Storage_ tab using the _Firebase Console_. It is the link URL without the prefix "gs://". If you have already uploaded a file into the root of the bucket using the _Firebase Console_, you can enter in the field _Object_ the file name only. For a file uploaded into a subfolder enter the file name and its folder path separated by a "/" in the field _Object_. Now you can press _Get Synchronous_ or _Get Asynchronous_ to retrieve the metadata of this object.

![For a stored file in the Firebase Storage you get information with the method Get](https://github.com/SchneiderInfosystems/FB4D/wiki/StorageGet.png)                                                                      

## First steps with _Firebase Functions_: Calling a back end function from an application

Before a server-side function can be started, a function that can be called via HTTP must be uploaded to Firebase. For this purpose pleaseread the Firebase documentation [firebase.google.com/docs/functions](https://firebase.google.com/docs/functions).

On the functions tab you can then call this function client-side and supply the arguments expected in the function. 

## First steps with _Vision ML_: Analyze images to locate objects, recognize text and more

For getting familary with the possibilities of Vision ML, it is recommended to read the introductions to ML Kit:
[firebase.google.com/docs/ml-kit](https://firebase.google.com/docs/ml-kit). 
Note, however, that FB4D offers only the cloud side image processing capabilities and does not include a local machine learning engine (Tensor Flow). Therefore, barcode scanning for example is not available.

This video [Vision ML Intro Demo](https://www.youtube.com/watch?v=M6c8vBn6Fs0) demonstrates the VisionML functionality integrated in the Intro Sample application.

For the first steps, the function _Annotate from file_ is recommended, which you can find in the VisionML tab in second line. First you have to provide a file in GIF, TIFF or PDF format as Base64. For this purpose use the "Upload File" button. Note that ML Vision does not support other file image formats. 

Then select the desired image processing functions under Feature. Press "Annotate from file" and check the results.

## First steps with _Gemini AI_

On the Gemini AI tab, the first step is to enter your private _Gemini AI API_ key within the Gemini Configuration. You will receive this API key after logging in to Google AI Studio. This key will save the _Demo App_ unencrypted in a local inifile and insert it again the next time it is started.
Follow this link to open the [Google AI Studio](https://aistudio.google.com/) and press the button Get API key.

> [!CAUTION]
> For windows platform you need to install the WebView2 SDK to enable _Edge_ in the _TWebBrowser_ instead of _IE_. This is required to display PDF as a document file and for modern HTML notation in the result, e.g. to view SVG vector drawings.

![Gemini AI in the Demo App](https://github.com/SchneiderInfosystems/FB4D/wiki/GeminiAI.png)

Start with a simple question for Gemini AI by entering your question in the prompt memo field and press the button _Ask Gemini AI_. The answer is output in various formats. On the one hand, the resulting JSON object from the Gemini AI web service is displayed in the _Raw JSON Result_ tab. 
In the _meta data_ tab, all meta information is extracted from the result. The processed prompt tokens and the number of tokens of the result are listed in the section _Usage_. The result state and the finish reason are displayed here. Safety ratings of the generated code are also output here.
The tab _Markdown formated result_ shows the created text which is extracted from the JSON object and is available in markdown format.
The tab _HTML formated result_ contains a web browser where the markdown text has been converted to HTML. FB4D uses for this purpose the submodule delphi-markdown from the Australian Delphi developer Grahame Grieve.

Within the request to provide a document or an image to which the question refers, a media file can be specified by using the _Load PDF_ and _Load Image_ buttons. 

The button _Next Question in Chat_ allows you to send the last question and answer pair together with a new question. If you press this button several times in a row, you enable a chat conversation with _Gemini AI_.

The _Calc Token of Prompt_ button allows you to calculate the cost of the currently entered question. The _Calc Token of Chat_ button calculates the token of the entire request including all answers and questions within the chat history. The cost of the output can only be limited by the model parameter _Max Output Token_.

In _Gemini Configuration_, you can specify alternative model parameters to influence the output of the Gemini AI if required. _Safty settings_ can be used to specify own security requirements when making a request in the AI.

This 47 minute video [Integrate Gemini AI into Delphi Apps](https://www.youtube.com/watch?v=ExtnRxLjD70), which was broadcasted in the Embarcadero Webinar Series on January 14th 2025, gives a good introduction to Gemini AI with FB4D. There are also many ideas of what can be done with NLP in a Delphi business application. 

If 47 minutes is too long for now, check this short video [Gemini AI and the PostIt Story](https://youtube.com/shorts/KEEV_IHYfdE) ...

... and don't forget to rate the video if it has helpful for you ??!
