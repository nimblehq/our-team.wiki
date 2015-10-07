## 1. Load extension into Chrome
Open ```chrome://extensions/``` in browser to see all extension and make sure to select developer mode on the top right. Select load unpacked extension on the top left and select the chrome extension project.

![](http://i.imgur.com/ek668Xt.png)

## 2. Chrome extension project structure

![](http://i.imgur.com/NzSqGFO.png)

source: http://code.tutsplus.com/tutorials/developing-google-chrome-extensions--net-33076

### Manifest
* manifest.json is the entry point of the extension. This file contains all information about the extension which written in one JSON object.
* The required properties are ```name``` ```version``` ```manifest_version```
* Another properties can be added to manifest.json depend on kind of the extension. e.g. ```browser_action``` ```page_action``` ```background```

### Background
* Invisible page that running while using extension
* Add this properties to manifest.json

```
"background": {
  "scripts": ["js/background.js"]
}
```

### Content Script
* This script run on specific page depend on property of manifest.json

```
"content_scripts": [
  {
    "matches": ["*://*.linkedin.com/*"],
    "js": ["js/content.js"]
  }
]
```

* ```matches``` property check the page the the script will run

### Browser Action
* Icon represent the extension on the right of address bar

![](http://i.imgur.com/LR1xrNp.png)

* Add this property to manifest.json

```
"browser_action": {
  "default_icon": "images/icon.png",
  "default_popup": "popup.html"
}
```

* ```default_popup``` property is the popup that show when icon is click

### Page Action
* Icon represent the extension in the right side of address bar

```
"page_action": {
  "default_icon": "images/icon.png",
  "default_popup": "popup.html"
}
``` 

* ```default_popup``` property is the popup that show when icon is click

## 3. Communication between popup, background and content_scripts
* Using ```chrome.runtime``` api to communicate between popup, background and content_script

* See example https://developer.chrome.com/extensions/messaging

* To enable popup communication you may need to add this permission to access the tabs

```
"permission": [
  "tabs"
]
```

* See example https://developer.chrome.com/extensions/tabs

## 4. Cross-Origin Resource Sharing (CORS)
Add the following code in to manifest.json to enable CORS

```
"permission": [
  "http://yourdomain.com"
]
```

## 5. Storage
* Chrome provide API to use the browser local storage by adding the following code

```
"permission": [
  "storage"
]
```

* See example https://developer.chrome.com/apps/storage