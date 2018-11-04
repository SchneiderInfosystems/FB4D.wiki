# Compiler Conditionals 

There are two compiler conditionals which shall be added into the project settings (usually for all configuration):
* $(FrameworkType): Because Delphi has no predefined compiler conditionals to distinguish between the Firemonkey and the VCL framework add for all projectt the **$(FrameworkType)** as defines to the project settings. It enables this case differentiation within _FB4D_.
* $TOKENJWT: When using the optional authentication token analysis for inspecting the token header and claims add the optional define **$TOKENJWT** to the project settings. It requires the OpenSSL library dll and the source of the JOSE sub library. Currently, JOSE is not ready for mobile platforms. If this conditional is not set, the function TokenJWT of the interface IFirebaseUser is always nil!
