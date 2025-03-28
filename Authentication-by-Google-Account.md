To get to know this complex workflow, we recommend using the demo application to get started. This workflow requires some preparations for your Firebase project and some things can go wrong.

![Sign In with Google Account in the Demo App](https://github.com/SchneiderInfosystems/FB4D/wiki/DemoApp-SignInWithGoogleAccount.png)

The red-bordered controls must be observed for this login variant, whereby the first upper field User EMail address is only optional and can be left empty at the beginning and should not be taken into account.

The following short video shows how authentication works when using an existing Google account. 

[Google OAuth2 Authentication with FB4D in Demo Application](https://youtu.be/DC6oaQC059M)

For this login, Google requires that the standard system Internet browser is operated by the user during login. It does not matter whether Edge, Chrome or Firefox is configured as the default browser on a Windows system. On a Mac system, Safari, Chrome or an alternative browser can also be defined as the default browser. 

For security reasons, Google prevents the embedding of a Chrome-based browser in the calling application, which would of course be much easier from a user perspective and would place fewer demands on users when switching back to their application. 

In contrast to the demo application, you will not display the ClientID and ClientSecret in a real application, but hide them as securely as possible in your application so that nobody can misuse your Firebase access information.



