# Compiler Conditionals 

There are two compiler conditionals that shall be added into the project settings in the section _Building/Delphi Compiler_ in the row _Conditional defines_:
* **$(FrameworkType)**: Because Delphi has no predefined compiler conditionals to distinguish between the Firemonkey and the VCL framework add the symbol _$(FrameworkType)_ into the conditional defines list of the project settings. This enables the differentiation of the framework within the _FB4D_ library.
* **TOKENJWT**: When using the optional authentication token analysis for inspecting the token header and claims (or verifying the token signature/claims), add the optional define `TOKENJWT` to the project settings. It requires the sources of the _delphi-jose-jwt_ submodule at compile time. On desktop platforms, the default crypto stack uses OpenSSL **1.0.2** DLLs (`libeay32.dll` / `ssleay32.dll`) next to the executable; alternatively, you can switch to _TaurusTLS_ (OpenSSL 1.1.x/3.x/4.x) or pure-Pascal _CryptoLib4Pascal_ (no native libraries required). Since _delphi-jose-jwt_ v4.1.0+, `TOKENJWT` also works on **iOS** (and Android) by registering `TJOSECryptoLibProviders.Register` (unit `JOSE.Providers.CryptoLib` in `submodules\delphi-jose-jwt\Source\Common`) at application startup. See [Install OpenSSL / Crypto Providers](Getting-Started-with-FB4D#install-openssl--crypto-providers) for details. If `TOKENJWT` is not set, the functions `TokenJWT`, `ClaimFieldNames`, and `ClaimField` of `IFirebaseUser` are not available!
* **MARKDOWN2HTML**: When want to use the `ResultAsHTML` method from the `IGeminiAIResponse` interface, you must include the optional define `MARKDOWN2HTML` in the list of conditional defines of your project settings.

After you have changed these project settings, you will need to clean up and rebuild your project to ensure that the new compilation conditions are used correctly.

# Search Paths for Submodules

In case the `TOKENJWT` compiler conditional is enabled integrate the JOSE-JWT library by adding the following two search paths to your project:
* submodules\delphi-jose-jwt\Source\Common
* submodules\delphi-jose-jwt\Source\JOSE

If you use the pure-Pascal _CryptoLib4Pascal_ provider stack (e.g. for **iOS** or OpenSSL-free deployments), run `Scripts\BuildCryptoLib.bat <BDSVersion> <Platform> <Config>` (e.g. `Scripts\BuildCryptoLib.bat 37.0 iOSDevice64 Debug`) to precompile the three submodules `SimpleBaseLib4Pascal`, `HashLib4Pascal`, and `CryptoLib4Pascal` into `submodules\_build\CryptoLib\<Platform>\<Config>`. Then add that single DCU folder to your project's search path, add `submodules\delphi-jose-jwt\Source\Common\JOSE.Providers.CryptoLib.pas` to your project, and call `TJOSECryptoLibProviders.Register;` at startup.

In case the `MARKDOWN2HTML` compiler conditional is enabled integrate the markdown3html library by adding the following search path to your project:
* submodules\delphi-markdown\source

When using the `FB4D.SelfRegistrationFra` GUI pattern (`GUIPatterns\VCL\FB4D.SelfRegistrationFra.pas` or `GUIPatterns\FMX\FB4D.SelfRegistrationFra.pas`) or rendering QR codes for [Multi-Factor Authentication (TOTP)](Multi-Factor-Authentication-TOTP), integrate the DelphiZXingQRCode library by adding the following search path to your project:
* submodules\DelphiZXingQRCode\source

# Prevent Compiler Warnings

Since the project offers some constructors in several variants, the following warning appears after starting with a new project: 

`E1029 Duplicate constructor XXX with identical parameters will be inaccessible from C++ disable`

It is recommended to change **Duplicate constructor/desctructor with identical parameters will be inacessible from C++** to false in the _Building/Delphi Compiler/Hints and Warnings_ section of the project settings. 

It is recommended to make all these changes once on the top level for target: **All Configuration - All platforms** .

# Warning when adding the FB4D source files to your project

In a new project, you can either add the FB4D source directory to the project path or add all source files in this directory to the project.

With the second approach, you may see the following message, as Delphi does not currently take the set conditionals into account by importing existing units. Simply ignore the following message. 

![image](https://github.com/SchneiderInfosystems/FB4D/wiki/DelphiWarning.png)
