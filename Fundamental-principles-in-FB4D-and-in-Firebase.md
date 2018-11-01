# Synchronous vs. Asynchronous Method Calls

This chapter explains the synchronous and asynchronous call types and describes their application.

## Introduction

Most of the interface methods are provided two times, once for synchronous and once for asynchronous calls. While the synchronous calls wait for the REST response and returns the answer directly to the caller, the asynchronous calls start a REST request only and return immediately to the caller thread. When later the REST response arrives, a call back function will be started. Asynchronous methods are recommended for calls from the main thread within a GUI application. In modern operating systems like Android or iOS it is forbidden to start an HTTP request directly in the main thread because the GUI is not responsive until the response arrives. That is why the simpler synchronous methods are limited for usage within background threads and GUI-less services.

## Parameters of Asynchronous Methods

Asynchronous procedure-methods require always two callback pointers for methods of a class. While the first call back will be used in success case the second callback is for error cases.
An additional string parameter, the **RequestID**, can be used for identifying the answer to a formerly started request.
The current version of the library supports only one pending call per method. It is planned to overcome this limitation in a future version of the library.

## Parameters of Synchronous Functions

Synchronous function-methods returns the result from the _Firebase_ either as JSON object or as interface to a data class of the FB4D library (e.g. _IFirestoreDocuments_ for queries from the _Firestore_ database). Synchronous methods are named with the extension **Synchronous** while the default asynchronous methods do not have an extension.

# Realtime Database vs. Firestore

[Firebase documentation about RT DB vs. Firestore](https://firebase.google.com/docs/database/rtdb-vs-firestore)