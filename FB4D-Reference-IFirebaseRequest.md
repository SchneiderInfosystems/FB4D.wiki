### Interface _IFirebaseRequest_

The class _TFirebaseRequest_ in the unit _FB4D.Request_ implements this class for send synchronous and asynchronous REST API requests to all _Firebase Services_.

The constructor for _TFirebaseRequest_ expects the base URI of the _Firebase Service_. The _RequestID_ is for asynchronous calls to identify the request within the callback functions. For synchronous calls the _RequestID_ is not required. Most _Firebase Service_ expects authentication. For this purpose the [_IFirebaseAuthentication_](FB4D-Reference-IFirebaseAuthentication) is used.
 
```pascal
constructor TFirebaseRequest.Create(const BaseURI: string; 
  const RequestID: string = '';
  Auth: IFirebaseAuthentication = nil);
```
