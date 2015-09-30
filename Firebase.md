# Firebase

Firebase is one of a Cloud-based Backend as a Service that provide data storage, user authentication and hosting service. The most interesting about the Firebase is a real-time database. Whenever there is a change on the database, the Firebase will let the clients know. So it is very suitable if you would like to build a real-time application.

## Features

1. **Real-time Database** - Firebase provides a real-time database allowing you to sync application data to all connected clients. Firebase is a NoSQL Database, so the data is stored in a JSON format.
2. **Authentication** - Firebase provides user authentication with email and password. It also allows you to integrate the authentication with Facebook, Twitter, Github, Google or even your custom site.
3. **Hosting** - Firebase lets you deploy your web application easily. The domain is firebaseapp.com or if you would like to use a custom domain, you can purchase the package. Moreover the Firebase also provides the SSL connection for every sites of yours.

## APIs
Firebase provides client libraries for many platforms listed below.
* [Web Platform (JavaScript)](https://www.firebase.com/docs/web/)
* [iOS](https://www.firebase.com/docs/ios/)
* [Android](https://www.firebase.com/docs/android/)
* [REST API](https://www.firebase.com/docs/rest/)

## Setting Up Firebase Backend
After you logged in, you will be navigated to your dashboard. On the dashboard, create your new application and you are ready to go.

There is no need to create the database schema. After you save the data, the data will be recorded to the database with key-value pairs that you created.  

![](http://i.imgur.com/PKfss4n.png)

## Accessing Data

To access the data in firebase, firstly you should create a reference to your database using the app url the we created.

`Firebase rootRef = new Firebase("https://fiery-fire-8110.firebaseio.com");`

Example Database  
![](http://imgur.com/guLSGuw.png)

You can drill down the database by appending child path to the url. For example:

* See all messages in database  
`Firebase messageRef = new Firebase("https://fiery-fire-8110.firebaseio.com/data/messages");`  
or `Firebase messageRef = rootRef.child(‘data’).child(‘messages’);`  
![](http://i.imgur.com/SPyOAnt.png)

* See message id ‘-K-STBXXwb5xe7DlweAL’ details  
`Firebase messageRef = new Firebase("https://fiery-fire-8110.firebaseio.com/data/messages/-K-STBXXwb5xe7DlweAL”);`  
or `Firebase messageRef = rootRef.child(‘data’).child(‘messages’).child(‘-K-STBXXwb5xe7DlweAL’);`  
![](http://i.imgur.com/N0bk9mE.png)

## Saving Data

To save data we call `setValue()` to the child we want.  
* Set message id ‘-K-STBXXwb5xe7DlweAL’ message value  
`rootRef.child(‘data’).child(‘messages’).child(‘-K-STBXXwb5xe7DlweAL’).child(‘message’).setValue(‘Hello World!’);`  
  
You can also save model class. Firebase will save value using
```  
Message message = new Message();
//Set message object value ...
rootRef.child(‘data’).child(‘messages’).child(message);
```

## Retrieving Data
Use `ref.addChildEventListener` to listen when data add, change or remove  
Use `ref.addListenerForSingleValueEvent` to read all the data only once  
Use `ref.addValueEventListener` to read all the data and listen for data change

## User Authentication
Firebase supports user registration and authentication with email and password.

To create new user  
`rootRef.createUser(userEmail, userPassword, resultHandler);`

Normally Firebase will generate user id for us and save user email and password data. If you would like to save other information about user. You can do that in resultHandler callback. The callback will return result with user id, you can save the data associate with the returned id.  
```
@Override  
public void onSuccess(HashMap<String, Object> result) {
    //Registration success, save user info to Firebase db
    String userId = result.get("uid")+"";  
    //Saving data with this userId ...  
}
```

To login  
`rootRef.authWithPassword(userEmail, userPassword, resultHandler);`

To logout  
`rootRef.unauth();`

You can see all registered user in the Dashboard > Login & Auth panel.  
![](http://i.imgur.com/7UT4CaZ.png)
 
 