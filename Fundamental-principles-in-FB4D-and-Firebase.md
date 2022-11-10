# Synchronous vs. Asynchronous Method Calls

This chapter explains the synchronous and asynchronous call types and describes their application.

## Introduction

Most of the interface methods are provided two times, once for synchronous and once for asynchronous calls. While the synchronous calls wait for the REST response and return the answer directly to the caller, the asynchronous calls start a REST request only and return immediately to the caller thread. When later the REST response arrives, a call back function will be started. Asynchronous methods are recommended for calls from the main thread within a GUI application. In modern operating systems like Android or iOS, it is forbidden to start an HTTP request directly in the main thread because the GUI is not responsive until the response arrives. That is why the simpler synchronous methods are limited for usage within background threads and GUI-less services.

> On the other hand, all asynchronous methods may only be used from the GUI thread, otherwise the synchronization to the calling thread will not work. The underlying `TThread.Synchronize` method is expected to work only between the GUI thread and a background thread. In services, threads and in the console application synchronous calls are therefore always to be used. 

## Parameters of Asynchronous Methods

Asynchronous procedure-methods require always two callback pointers for methods of a class. While the first call back will be used in success case the second callback is for error cases.
An additional string parameter, the **RequestID**, can be used for identifying the answer to a formerly started request.
The current version of the library supports only one pending call per method. It is planned to overcome this limitation in a future version of the library.

## Parameters of Synchronous Functions

Synchronous function-methods returns the result from the _Firebase_ either as a JSON object or as an interface to a data class of the FB4D library (e.g. _IFirestoreDocuments_ for queries from the _Firestore_ database). Synchronous methods are named with the extension **Synchronous** while the default asynchronous methods do not have an extension.

# Real-time Database vs. Firestore

The _FB4D_ library supports both generations of Non-SQL Firebase database but there is one important difference: 
Because the current beta version of _Firestore_ does not has a _REST-API_ for notification to data changes this function is also not offered in the _FB4D_ library. 

For the _real time database_, the library _FB4D_ offers a listening method that opens a long-running _REST_ call. 
The only limitation of the current version of _FB4D_ is a consequence of a bug in the underlying Delphi component _THTTPClient_. A long-time running call cannot be stopped without receiving new data from the _Firebase_ server.
That is why the _FB4D_ brings a built-in workaround which sends a data change to _Firebase_ before the listener can be stopped.

For more information about the differences see also the _Google Firebase Documentation_:
[Firebase documentation about RT DB vs. Firestore](https://firebase.google.com/docs/database/rtdb-vs-firestore)