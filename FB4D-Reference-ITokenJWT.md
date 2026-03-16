### Interface _ITokenJWT_

This interface is implemented in the unit _FB4D.OAuth_ but usually you do not need to create an instance of this class by yourself because you get an object with this interface by the getter method _IFirebaseAuthentication.TokenJWT_.

With the `VerifySignature: boolean` method, the _FB4D_ library offers you to proof cryptographically the authenticity of the token by checking the signature of the token with Google's public key. For this purpose, _FB4D_ loads an _X509_ certificate from the Google web services and extracts the public key from the certificate. 

For these complex cryptographic functions, the _FB4D_ uses the _OpenSSL_ library. Depending on the Operation system you have to install the binaries of OpenSSL or you can deploy the library files **libeay32.dll** and **ssleay32.dll** (for Windows platforms) together with your binaries. For more information about the compilation and installation of the _OpenSSL_ library see also the
[OpenSSL wiki](https://wiki.openssl.org/index.php/Compilation_and_Installation#OS_X).

Because the deployment of the _OpenSSL_ library files is on some platforms a little bit tricky and not all projects require this high-security level in order to prevent a man-in-the-middle-attack you have to define the condition compiling switch `TOKENJWT`  in order to get an object with the method _IFirebaseAuthentication.TokenJWT_. If this compiler switch is not defined the _IFirebaseAuthentication.TokenJWT_ will be returning always `nil` and you do not need to deploy any _OpenSSL_ library files.

The next two functions return the header and the claim part of the _JWTToken_:
```pascal
function GetHeader: TJWTHeader;
property Header: TJWTHeader read GetHeader;

function GetClaims: TJWTClaims;
property Claims: TJWTClaims read GetClaims;
```

For display the content of claims the following four methods or its corresponding property are prepared to use.
```pascal
function GetNoOfClaims: integer;
property NoOfClaims: integer read GetNoOfClaims;
```
This function get the number of claims while the next function returns the name of a claim. Ensure that the Index is between 0 and NoOfClaims - 1.
```pascal
function GetClaimName(Index: integer): string;
property ClaimName[Index: integer]: string read GetClaimName;
```
The next value returns the value of a claim. Thereby the first method returns the value as a JSON value while the second method converts the content to a string field, where eg. nested JSON objects will be returned as JSON objects.
```pascal
function GetClaimValue(Index: integer): TJSONValue;
property ClaimValue[Index: integer]: TJSONValue read GetClaimValue;

function GetClaimValueAsStr(Index: integer): string;
property ClaimValueAsStr[Index: integer]: string read GetClaimValueAsStr;
```