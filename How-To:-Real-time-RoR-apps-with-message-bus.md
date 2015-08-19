## 1. Setup Redis

Make sure that Redis is installed on the machine.

To install Redis, enter the following command:
    
    $ brew install redis

Then to start Redis server, enter this command:

    $ redis-server

Or you can run it in the background using Homebrew services: 

    $ brew services start redis

For more information about Homebrew services, please visit [this link](https://robots.thoughtbot.com/starting-and-stopping-background-services-with-homebrew).

***

## 2. Setup Message Bus

First add 'message_bus' gem in Gemfile and run bundle install:

    gem 'message_bus'

Next, copy `message-bus.js` file from [this](https://github.com/SamSaffron/message_bus/blob/master/assets/message-bus.js), place it in `vendor/assets/javascripts` or `app/assets/javascripts` folder and then include the following in `application.js`

    //= require message-bus

Then configure Redis setting in `config/initializers/message_bus.rb`, like

    MessageBus.redis_config = { url: REDIS_URL }

Now you are ready for **REAL-TIME**

***

## Example

Let's say you have a Notification model and you would like to notify to all users that currently using your application when a new notification was created, you can publish-subscribe the data like,
    
**Server side**

```ruby
# app/model/notification.rb

class Notification < ActiveRecord::Base
  after_create :publish_new_notification

  private 
    def publish_new_notification
      MessageBus.publish "notifications/new", self.to_json
    end
end
```

**Client side**

```javascript
// notification.js

MessageBus.start(); // call once at startup

// how often do you want the callback to fire in ms
MessageBus.callbackInterval = 500;
MessageBus.subscribe("notifications/new", function(data){
    // data = data shipped from server side
    // Convert a JSON string to an object
    var dataObject = JSON.parse(data);
    
    // Alert a notification to the users using sweetAlert
    swal({
        title: dataObject.title,
        text: dataObject.description
    });    
});
```
For more information about 'message_bus' gem, please visit [this repo](https://github.com/SamSaffron/message_bus)