### Interface _IFirebaseFunctions_ 

_Firebase Cloud Functions_ let you automatically run backend code called from your application. 

For understanding the concept of the _Cloud Functions_ read this first: [Cloud Functions Documentation from Firebase](https://firebase.google.com/docs/functions). Afterward, you have to write your first _Firebase Function_ and deploy it your _Firebase Project_: see also [Firebase Functions Getting Started Documentation](https://firebase.google.com/docs/functions/get-started).

_FB4D_ offers the following interface for calling a cloud function from your application and passing the parameters of the function and retrieving the result of the called function.

```
  TOnFunctionSuccess = procedure(const Info: string; ResultObj: TJSONObject) of
    object;
  IFirebaseFunctions = interface(IInterface)
    procedure CallFunction(OnSuccess: TOnFunctionSuccess;
      OnRequestError: TOnRequestError; const FunctionName: string;
      Params: TJSONObject = nil);
    function CallFunctionSynchronous(const FunctionName: string;
      Params: TJSONObject = nil): TJSONObject;
  end;
```

Suppose you have the following function _addMessage_ deployed to _Firebase_.
```
exports.addMessage = functions.https.onCall((data, context) => {
  const text = data.text;
  // ...
});
```

You can call this function from your application with the following code:

```
var
  Params, ResObj: TJSONObject;
begin
  Params := TJSONObject.Create;
  Params.AddPair('text', 'Your Message');
  ResObj := IFirebaseConfiguration.Functions.CallFunctionSynchronous('addMessage', Params);
end;
```