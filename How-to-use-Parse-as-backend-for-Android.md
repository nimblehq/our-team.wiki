### What is Parse used for? ###
* Used as backend side.
* Storing data on cloud, providing push notification…

### Fast initiation on Parse.com:
* Register for a new Account.
* Create a new Project:
![](https://cloud.githubusercontent.com/assets/13435717/10191673/49e0f0b4-67a0-11e5-9282-5e7eaebc3972.png)
* Start adding:
 * New Class - as a table (in database).
 * New Column - as a new attribute with defined value type.
 * New Row - as a new record in table.
 * User - as this class can be used for authentication.
![](https://cloud.githubusercontent.com/assets/13435717/10191702/959e82b4-67a0-11e5-9fcf-b5c600cd52f2.png)

### Fast initiation in Android Studio:
* Create a new Project
* Getting the latest SDK package from: HERE and import to project.
* or define & sync in Gradle: 
![](https://cloud.githubusercontent.com/assets/13435717/10191726/df8463a8-67a0-11e5-9b87-65485cba065c.png)

* Then comeback to Parse.com -> to Settings -> Keys and get the 2 keys: Application ID & Client Key:
![](https://cloud.githubusercontent.com/assets/13435717/10191761/21d9efe8-67a1-11e5-9d87-61f6c75b1b78.png)

* Get in your first Application class or MainActivity, initiate on onCreate( ) with the previous key and initialize( ), do something like this:
![](https://cloud.githubusercontent.com/assets/13435717/10191791/60b60a6c-67a1-11e5-9a6d-8fd6891f6d3d.png)

### Simple approach with Parse’s component from ParseSDK:
* Parse sdk provides special Object for specific query on some tables, such as: ParseUser, ParsePush, ParseInstallation...
* ParseUser is used for running query on default table [User] or authentication with User identification, authentication can be made like this:
![](https://cloud.githubusercontent.com/assets/13435717/10191833/d9d8a4b8-67a1-11e5-9d0e-252ee26869fd.png)
* We may decide to have or not having the CallBack for doing something else after the task finishing its work in background.

* To make a simple GET query on a table:
 * Using ParseQuery<T extends ParseObject> ( “TABLE_NAME”)
 * Adding params and call findInBackground(with CallBack)
 * Example:
![](https://cloud.githubusercontent.com/assets/13435717/10191903/72c2c302-67a2-11e5-8171-a3089ed887a7.png)

### Conclusions:
####Advantages:####
 * Fast services on backend side.
 * Easy to start implementation.
 * Various tools provided by Parse: social lib, push notification via gcm

####Disadvantages:####
 * Push notifications sometimes take it really long for completely being sent.
 * Limit to only 1000 results per query.
 * ???