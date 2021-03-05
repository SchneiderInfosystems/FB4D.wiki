# The Self Registration Workflow

Often, a self-registration workflow is used for e-mail/password authorization, in which users register themselves.
For this purpose, the FB4D offers a prepared frame that checks in the first step whether an e-mail address has already been registered. If the email is known, the password must be entered and checked. The user can reset his password. He receives a mail directly from the Firebase Authentication Server and sets his password outside the application.
If the e-mail is unknown, ie when logging in for the first time, a new user is registered and an initial password must be entered. In addition, the frame also supports automatically sign-in by using the last saved refresh token. 

This whole workflow is implemented in unit `FB4D.SelfRegistrationFra` for both frameworks (FMX and VCL) and can be easily integrated into your application. For this purpose just add this unit `GUIPatterns\FMX\FB4D.SelfRegistrationFra.pas` or `GUIPatterns\VCL\FB4D.SelfRegistrationFra.pas` depending on your used framework.

### Self Registration Diagram

![Diagram](https://github.com/SchneiderInfosystems/FB4D/wiki/DiagramSelfRegistration.png)
:mag_right: [Show larger diagram](https://github.com/SchneiderInfosystems/FB4D/wiki/DiagramSelfRegistration.png)

There are two start methods available:

    procedure TFraSelfRegistration.Initialize(Auth: IFirebaseAuthentication;
       OnUserLogin: TOnUserResponse; const LastRefreshToken, LastEMail: string = '';
       AllowSelfRegistration: boolean = true;
       RequireVerificatedEMail: boolean = false;
       RegisterDisplayName: boolean = false);

Or in cases where the Authentification object shall be initialized not before first use, the following method can be used:

    procedure TFraSelfRegistration.InitializeAuthOnDemand(OnGetAuth: TOnGetAuth;
      OnUserLogin: TOnUserResponse; const LastRefreshToken, LastEMail: string = ''; 
      AllowSelfRegistration: boolean = true; 
      RequireVerificatedEMail: boolean = false;
      RegisterDisplayName: boolean = false);

The parameters _LastRefreshToken_, _LastEMail_, _AllowSelfRegistration_, and _RequireVerificatedEMail_ are optional. If automatic login is not to be used, the _LastRefreshToken_ should be empty. If you do not want to enable the self-registration part, you must set _AllowSelfRegistration_ to false. If you want to ensure that only users with a verified email address can be signed-in, you must set _RequireVerificatedEMail_ to true. If your application requires a display name for the user in addition to the email address, you can enable the _RegisterDisplayName_ flag. This will request and store a display name when a new user registers for the first time.

Once a user is validly logged in, the application is notified via the _OnUserResponse_ callback method:

    TOnUserResponse = procedure(const Info: string; User: IFirebaseUser) of object;

