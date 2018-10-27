This chapter explains the synchronous and asynchronous call types and describes their application.

## Introduction

Most of the interface methodes are provided two times, once for synchronous and once for asynchronous calls. While the synchronous calls waits for the REST response and returns the answer directly to the caller, the asynchronous calls starts a REST request only and return immediately to the caller thread. When later the REST response arrives, a call back function will be started. Asynchronous methods are recommended for calls from the mainthread within a GUI application. In modern operating systems like Android or iOS it is forbidden to start an HTTP request directly in the main thread because the GUI is not responsive until the response arrives. That is why the simpler synchronous methods are limited for usage within background threads and GUI less services.

## Parameters of Asynchronous Methods

Asynchronous methods requires always two call back pointers for methods of a class. While the first call back will be used in success case the second call back is for error cases.
An additional string parameter, the **RequestID**, can be used for identifying the answer to a formerly started request.
The current version of the library supports only one pending call per method. It is planned to overcome this limitation in a future version of the library.