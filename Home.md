## Infrastructure
### API
#### .NET Core
#### Firebase 
  * (so we can use their authentication methods)
#### Docker
Everything should be containerized. Including the dev environments.


### UI
* Desktop: Electron w/ React
* Web: React
* iOS: Swift
* Android: Kotlin

## Domain
Below is a first draft of a schema for the app
```jsonc
// user profile info
{
  "username": "",
  "userid": "",
  "profileImageUrl": ""
},
//contacts
{
  "userId": "",
  "contacts": 
  [
    {
      "username": "",
      "userid": "",
      "profileImageUrl": ""
    }
  ]
},
// user chats
{
  "chatroomId": "",
  "members": 
  [
    { 
      "username": "", 
      "userId": "", 
      "profileImageUrl": ""
    }
  ],
  "messages": 
  [
    {
      "messageId": "",
      "senderId": "",
      "content": "", // for now, content will just be a string. In the future it should be expanded to allow for more interesting content
      "timestamp": "",
      "readReceipts": [] // array should just contain userIds
    }
  ]
}
// user notifications
{
  "userId": "",
  "notifications": 
  [
    {
      "notificationId": "",
      "subject": "",
      "message": "",
      "action": {} // to be defined. This contain everything the UI needs to resolve where it needs to go or what it needs to do
    }
  ]
}
```