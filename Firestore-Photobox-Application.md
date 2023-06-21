This sample application demonstrates the use of the _Firestore_ and the _Firestore Listener_ and for the storage of the photos the _Storage_ was integrated. For the analysis of the photos the `VisionML` is used.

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