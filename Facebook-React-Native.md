React Native is use for building Native Application based on JavaScript and React. So once we already learned, we can write an application on Both iOS and Android Platform.

##Installation
- install Node.js
- install Watchman ```brew install watchman```
- install React CLI ```npm install -g react-native-cli```

###Create and run the Project
1. cd to the directory
2. run ```react-native init <project-name>``` command, This will generate all project structure in the project directory.
3. ```cd <project-name>```
4. run ```react-native run-android``` to start the app on your emulator or device.

##Coding Your First React Native App
Right now, you project directory will be already structured and ready to run. There will be two important files to start on
* index.android.js
* index.ios.js

These files are the default first page of our app but your can point your first page to another file. For Android goto your MainActivity.java in android/app/src/main/java and change the module name.

<img src="http://i.imgur.com/CiXtZvs.png" width="650">

** In your index file should register your first component by
```AppRegistry.registerComponent('ProjectName', () => Component);```

###Component
The React Native app is based on components, so your app will be consisted of many components working together. Your component file will be something like this (ES6 way).

<img src="http://i.imgur.com/ccV0NmE.png" width="650">

When the state of the component is changed, React will re-rendered the component. So the render method will be called many times.

In your component class , you can have many methods you want. But if you want to use ```this``` in your method, you have to pre-bind in constructor ```this.method = this.method.bind(this);``` or use ```method = () => {}```. [more info](https://facebook.github.io/react/blog/2015/01/27/react-v0.13.0-beta-1.html#autobinding)

###Styling a component
Styling component in react native use Javascript. Basically you just create a react style and apply to your component by ```<View style={styleComponent.styleName}>```

**Simple styling example**

<img src="http://i.imgur.com/S5W9yhw.png" width="350">

<img src="http://i.imgur.com/dHCCkBV.png" width="500">

You can have many style on one component by specify in ```[styles.style1, styles.style2]``` and if there is the same properties, it will override (the right will be override the left). 

Also you can have a condition style by ```[styles.base, this.state.active && styles.active]```. so the ```styles.active``` will be apply when state of component is active.

More about [using styles](http://facebook.github.io/react-native/docs/style.html#using-styles) | [styling properties](https://facebook.github.io/react-native/docs/style.html#supported-properties)

##Running and Debugging
You can run the app by running ```react-native run-android``` on your project directory. And when there is any change on your code and you want to run. You can shake the device or click menu button on emulator, the dev menu will appear. Then select reload JS and it will reload your app again.

**Auto reload app when JS is changed**

If you would like to have the app reloaded whenever you change your code and save. You can select **Dev Settings** from dev menu and tick **Auto reload on JS Change**. Also you have to set up host and port on **Debug server host & port for device**.

**Debug in Chrome**

You can also use ```console.log``` for debugging your code. Select **Debug in Chrome** in dev menu to see your log in chrome browser.
