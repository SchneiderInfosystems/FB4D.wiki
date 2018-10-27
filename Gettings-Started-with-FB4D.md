For your first steps with the _Firebase for Delphi Library_ this documentation contains the necessary information.

## Be familiarly with Firebase

A good starting point is the documentation from _Google_:
https://firebase.google.com/docs .

Before you can use this library, you need your own _Firebase_ project. For this purpose create a test project in the _Firebase Console_ at
https://console.firebase.google.com .

For the access of the _Firebase REST API_ you need your **Project ID** and the **Web API Key** from the project settings. You get this information from the _Firebase Console_ from _Settings/General/Your Project_.  

### Setup Authentication Methods

In order to allow users to access your _Firebase_ cloud database you have to setup the authentication methods.
For this purpose setup in the _Firebase Console_ in the area of _Authentication_ the _Sign-in method_. The current version of the libray *FB4D* supports the following sign-in providers only:
* Email/Password
* Anonymous
For first tests enable at least the Email/Password provider. 

You can either register your first user in the _Firebase Console_ (_Authentication/Users_) or you can use the *DemoFB4D* application from *Samples/Intro*.
