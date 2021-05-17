# Compiler Conditionals 

There are two compiler conditionals that shall be added into the project settings (best for **all configuration**):
* **$(FrameworkType)**: Because Delphi has no predefined compiler conditionals to distinguish between the Firemonkey and the VCL framework add the symbol _$(FrameworkType)_ into the conditional defines list of the project settings. This enables the differentiation of the framework within the _FB4D_ library.
* **TOKENJWT**: When using the optional authentication token analysis for inspecting the token header and claims add the optional define _TOKENJWT_ to the project settings. It requires while run time the _OpenSSL_ library DLL beside of the executable and for compile-time the sources of the _JOSE_ sublibrary. Currently, _JOSE_ is not ready for mobile platforms. If this conditional is not set, the functions _TokenJWT_, _ClaimFieldNames_ and _ClaimField_ of the interface _IFirebaseUser_ are not available!

After changing these project settings you need to clean and rebuild your project to ensure, that the new compiling conditional are properly used.
