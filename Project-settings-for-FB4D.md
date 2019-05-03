# Compiler Conditionals 

There are two compiler conditionals which shall be added into the project settings (best for all configuration):
* **$(FrameworkType)**: Because Delphi has no predefined compiler conditionals to distinguish between the Firemonkey and the VCL framework add the symbol _$(FrameworkType)_ into the conditional defines list of the project settings. This enables the framework differentiation within the _FB4D_ library.
* **TOKENJWT**: When using the optional authentication token analysis for inspecting the token header and claims add the optional define _TOKENJWT_ to the project settings. It requires at run time the _OpenSSL_ library dll beside of the executable and at compile time the sources of the _JOSE_ sub library. Currently, _JOSE_ is not ready for mobile platforms. If this conditional is not set, the function _TokenJWT_ of the interface _IFirebaseUser_ is always nil!
