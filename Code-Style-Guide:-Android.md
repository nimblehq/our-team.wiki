This style guide is a work in progress and we will add, change, remove elements as soon as we can see better ways to build Android projects. Feedback is welcome

Initially inspired by: https://github.com/futurice/android-best-practices

### Java packages structure

In many situations we need to initialize 3rd party SDKs, register application wide listeners and instantiate application managers or maintain the application global state we strongly recommend to create a `ProjectApplication` class that extends `Application` or `MultidexApplication`.

Android fragments and activities behave like views and controllers hence we group them under the `ui` package. Activities stay at the top-level package and fragments on a sub-package as they are going to be used by activities and are part of the UI and any fragment must be attached to an Activity. The `views` subpackage contains custom elements such as custom buttons, custom text views, custom toggle buttons or other UI elements that could be reused in any of fragments or activities. Adapters use models to populate a UI element but contains mainly UI code / ways to optimize the presentation of data (e.g. classes that extend ArrayAdapter, etc.) so we create a specific subpackage.

Application wide classes that don't belong to `ui` or `models` belong to `managers` package for example an AnalyticsManager or a service such as `GcmService` that receives and process google cloud messages would belong to this package in order to keep the Application class or Activities (in case you don't create a custom Application class) as clean as possible. 

Miscellaneous data processing classes, such as "DateUtils", stay in the `utils` package. 

Application wide events that could be intercepted by any other class should go to `events` package as these can be used at an Application, Activity, Fragment and Service level.

The following is the structure of a typical Android project:

```
com.nimbl3.project
├─ models
├─ managers
├─ utils 
├─ events
├─ ui
│  ├─ adapters
│  ├─ views 
│  ├─ dialogs
│  └─ fragments
└─ ProjectApplication.java
   
```