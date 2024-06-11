This sample application demonstrates the use of the _Firestore Listener_.

For preparation you need a new Firebase project, where you have to define the following access rules for the _Firestore_:

    rules_version = '2';
    service cloud.firestore {
       match /databases/{database}/documents {
         match /Chat/{chatID} {
           allow read: if request.auth != null; 
           allow create: if request.auth.uid == request.resource.data.UID;
           allow update, delete: if request.auth.uid == get(/databases/$(database)/documents/Chat/$(chatID)).data.UID;
         }
       }
    }

This rule allows any registered user to read all documents in the Chat Firestore collection, but only the author of a message can make changes to that message or delete that message after it is created.

The application uses the self-registration workflow and asks for a Nik name (display name) when registering a new user. 
In addition, the new profile image function from FB4D.SelfRegistrationFra was used too. For use the _Firebase Storage_, the following access rules must first be set in the _Storage_:

    rules_version = '2';
    service firebase.storage {
       match /b/{bucket}/o {
         match /userProfiles/{userID} {
           allow read: if request.auth != null;
           allow write: if request.auth.uid == userID;
         }
      }
    }

This rule prevents a user from creating a profile picture for another user or from changing or deleting it afterward.

As this application uses the self-registration workflow you need firstly to [disable the email enumeration protection](https://github.com/SchneiderInfosystems/FB4D/wiki/Self-Registration-Workflow#disable-the-email-enumeration-protection-within-the-firebase-console-before-using-this-workflow) for a newly created Firebase project.

Run the application multiple times on different platforms and register different users on each running application. On the left side of the list-view, all messages from other users appear. On the right side, the messages that you have entered with the registered user appear, regardless of whether the message was entered in this application or on an application running on another platform. Your own chat messages can be corrected and deleted afterward.

The following screenshot shows the application in action on an Android phone. The screenshot was slightly pimped-up for the visualization of the Chat's edit function. 

![Firestore Simple Chat Demo App running on an Android Phone](https://github.com/SchneiderInfosystems/FB4D/wiki/FSSimpleChat.jpg)

**Hint:** 
In this project, the old document loading without Object-To-Document mapper was still used. Today it is recommended to use the new Object-To-Document mapper straight away.