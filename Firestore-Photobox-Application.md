This sample application demonstrates the use of the _Firestore_ and the _Firestore Listener_. For the storage of the photos the _Storage_ is integrated. For the analysis of the photos the *VisionML* is used.

This was the initial requirements for the *Photobox* Application, which was shown for the first time at a workshop at EKON26 in November 2022:

* A Firemonkey application for Windows/Android shall be implemented.
* The application shall identify the user while startup by email and password by using a self registration workflow.
* After logging in again on the same device, the auto login on the device allows a quick login thanks to saving the refresh token
* The application shall manage the user's photos, either uploaded from the photo library (on Windows the pictures folder) or taken from the camera.
* Simultaneously running applications where the same user is logged in will immediately see all newly created photos from other devices.
* While uploading new photos the system shall catch image captions retrieve from the Vision ML service.
* Firestore and storage are protected by access rules so that each user sees only his own uploaded photos.

![PhotoBox Application]((https://github.com/SchneiderInfosystems/FB4D/wiki/PhotoBox.jpg)

For preparation you need a new Firebase project, where you have to define the following access rules for the _Firestore_:

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /photos/{photoID} {
          allow read:
            if (request.auth.uid != null) &&
               (request.auth.uid == resource.data.createdBy);
          allow write:
            if (request.auth.uid != null) &&
               (request.auth.uid == request.resource.data.createdBy); 
         }
       }
    }

This rule allows each registered user to read only the documents in the photo collection that he created himself. Compare this solution also with the chat application, where all documents are readable.

To use the _Firebase Storage_ for storing photos, the following access rules must first be set in the _Storage_:

    rules_version = '2';
    service firebase.storage {
       match /b/{bucket}/o {
         match /photos/{userID}/{photoID} {
           allow read, write: 
             if request.auth.uid == userID;
         }
      }
    }

This rule prevents a user from changing and viewing pictures for another user.

The multi-device application contains a tab control with 3 tabs. The first tab _Register_ contains the self-registration frame. The second tab "Box" provides a master detail view with a list of all uploaded photos on the left side. On the right side a preview of the photo can be displayed. Photos for upload can be selected from the Photo library on the one hand, or obtained from the camera by using the tab _CaptureImg_. The toolbar on the top allows you to upload, download and delete photos.

