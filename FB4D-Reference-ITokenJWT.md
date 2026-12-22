### Interface _ITokenJWT_

This interface is implemented in the unit _FB4D.OAuth_ but usually you do not need to create an instance of this class by yourself because you get an object with this interface by the getter method _IFirebaseAuthentication.TokenJWT_.

With the `VerifySignature: boolean` method, the _FB4D_ library offers you to prove cryptographically the authenticity of the token by checking the signature of the token with Google's public key. For this purpose, _FB4D_ loads an _X509_ certificate from the Google web services and extracts the public key from the certificate.

For these cryptographic functions, _delphi-jose-jwt_ (v4.3.0+) provides three interchangeable crypto provider stacks (`submodules/delphi-jose-jwt/Docs/providers.md`):
* **Default (`JOSE.Providers.Default`)**: Uses **OpenSSL 1.0.2** via Indy (`libeay32.dll` and `ssleay32.dll` on Windows). Registered automatically on non-iOS platforms.
* **TaurusTLS (`JOSE.Providers.TaurusTLS`)**: Uses **OpenSSL 1.1.x, 3.x, or 4.x** via TaurusTLS (`TJOSETaurusTLSProviders.Register;`).
* **CryptoLib4Pascal (`JOSE.Providers.CryptoLib`)**: Pure-Pascal implementation requiring **no OpenSSL or native libraries** (`TJOSECryptoLibProviders.Register;`). Enables full signature verification (including X.509 certificate extraction) on **iOS** and **Android** as well.

Because setting up the crypto dependencies is not required for every project (unless you need full cryptographic token verification on the client), you have to define the conditional compiler switch `TOKENJWT` in order to get an object from _IFirebaseAuthentication.TokenJWT_. If this compiler switch is not defined, `IFirebaseAuthentication.TokenJWT` is not available and you do not need any crypto provider dependencies.

In addition to `VerifySignature`, use `VerifyClaims` to validate the Firebase ID token claims against your Firebase project:
```pascal
function VerifyClaims(const ProjectID: string = ''): boolean;
```
When `IFirebaseAuthentication` is obtained from `IFirebaseConfiguration.Auth`, the `ProjectID` is forwarded automatically so you can simply call `fUser.TokenJWT.VerifyClaims` (or combined: `fUser.TokenJWT.VerifySignature and fUser.TokenJWT.VerifyClaims`). If `TTokenJWT` is constructed standalone without a `ProjectID`, pass it explicitly or an `ETokenJWT` exception is raised. `VerifyClaims` checks:
* Header `alg` equals `'RS256'`
* `iss` equals `'https://securetoken.google.com/' + ProjectID`
* `aud` equals `ProjectID`
* `sub` is a non-empty string (max 128 characters)
* `exp` is a numeric UTC timestamp in the future
* `iat` is a numeric UTC timestamp in the past (with a 5-minute clock skew tolerance)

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