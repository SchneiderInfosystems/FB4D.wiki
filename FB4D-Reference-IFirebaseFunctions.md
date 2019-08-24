### Interface _IFirebaseFunctions_ 

_Firebase Cloud Functions_ let you automatically run backend code called from your application. 

For understanding the concept of the _Cloud Functions_ read this first: [Cloud Functions Documentation from Firebase](https://firebase.google.com/docs/functions).

_FB4D_ offers the following interface for calling a cloud function and pass parameters for the function.

```
  TOnFunctionSuccess = procedure(const Info: string; ResultObj: TJSONObject) of
    object;
  IFirebaseFunctions = interface(IInterface)
    procedure CallFunction(OnSuccess: TOnFunctionSuccess;
      OnRequestError: TOnRequestError; const FunctionName: string;
      Params: TJSONObject = nil);
    procedure CallFunctionSynchronous(const FunctionName: string;
      Params: TJSONObject = nil);
  end;
```