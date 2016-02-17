# Best practices in Android development

This style guide is a work in progress and we will add, change, remove elements as soon as we can see better ways to build Android projects. Feedback is welcome

Initially inspired by: https://github.com/futurice/android-best-practices

### Java packages structure

In many situations we need to initialize 3rd party SDKs, register application wide listeners and instantiate application managers or maintain the application global state we strongly recommend to create a `ProjectApplication` class that extends `Application` or `MultidexApplication`.

Android fragments and activities behave like views and controllers hence we group them under the `ui` package. Activities stay at the top-level package and fragments on a sub-package as they are going to be used by activities and are part of the UI and any fragment must be attached to an Activity. The `views` subpackage contains custom elements such as custom buttons, custom text views, custom toggle buttons or other UI elements that could be reused in any of fragments or activities. Adapters use models to populate a UI element but contains mainly UI code / ways to optimize the presentation of data (e.g. classes that extend ArrayAdapter, etc.) so we create a specific sub package.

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

### Libraries

**[ButterKnife](https://github.com/JakeWharton/butterknife/)** Field and method binding for Android views which uses annotation processing to generate boilerplate code for you.

ButterKnife allows you to remove boilerplate code in the way of findViewById and anonymous click listers. Is really useful to keep the codebase clean and as ButterKnife does the view, resource and listeners injection on compile time, seems ideal as we won't be adding performance overhead.

**[Gson](https://github.com/google/gson)** is a Java library for converting Objects into JSON and vice-versa via a traditional JSON-POJO data binding. It's a lightweight library. Other alternatives:
[Jackson](http://wiki.fasterxml.com/JacksonHome)
[Json-smart](https://code.google.com/p/json-smart/) and [Boon JSON](https://github.com/RichardHightower/boon/wiki/Boon-JSON-in-five-minutes)

**[RxAndroid](https://github.com/ReactiveX/RxAndroid)** Doing asynchronous and event-based programming on Android. It allows you to observe on event stream and react accordingly. [Learn more about Reactive Programming](https://gist.github.com/staltz/868e7e9bc2a7b8c1f754)

**Networking, caching, and images.** There are a couple of battle-proven solutions for performing requests to backend servers, which you should use perform considering implementing your own client. Use

*[Robospice](https://github.com/stephanenicolas/robospice)* RoboSpice is a modular android library that makes writing asynchronous long running tasks easy. It helps to manage caching

*[Picasso](http://square.github.io/picasso/)* Picasso allows for hassle-free image loading in your application—often in one line of code!

*[Retrofit](http://square.github.io/retrofit/)* Retrofit turns your REST API into a Java interface.

For JSON API, we can implement Retrofit Converter to convert JSON response. To achieve that, we override fromBody and toBody method to convert from and to JSON then we set this converter to Robospice/Retrofit Request.
 
Other alternatives: 
[Volley](https://android.googlesource.com/platform/frameworks/volley) 

*[OkHttp](http://square.github.io/okhttp/)* for efficient HTTP requests

The combination of Robospice, Picasso, Retrofit and OkHttp allows to write less verbose applications.

TODO: Otto vs GreenRobot?

### Resources [WIP]

**Naming.** Follow the convention of prefixing the type, as in `type_foo_bar.xml`. Examples: `fragment_contact_details.xml`, `view_primary_button.xml`, `activity_main.xml`.

**Organizing layout XMLs.** If you're unsure how to format a layout XML, the following convention may help.

- One attribute per line, indented by 4 spaces
- `android:id` as the first attribute always. To name attributes id's we could follow the following convention
`parent_name_{object_type}_id`

object_type: tv for TextView, iv for ImageView 

- `style` comes second
- `android:layout_****` attributes after style if any
- Rather than hard coding `android:text`, consider using [Designtime attributes](http://tools.android.com/tips/layout-designtime-attributes) available for Android Studio such as `tools:src`, `tools:text`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical" >

    <TextView
        android:id="@+id/name"
        style="@style/"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentRight="true"
        android:text="@string/name" />

    <include layout="@layout/reusable_part" />

</LinearLayout>
```

### Activities and Fragments

**Fragment**

Every fragment must have a static method called newInstance. In this method we should create fragment instance and set argument for this instance.

```java
public static UserProfileFragment newInstance(int userId) {
   UserProfileFragment fragment = new UserProfileFragment();
   Bundle args = new Bundle();
   args.putInt(“userId”, userId);
   fragment.setArguments(args);
   return fragment;
}
```

Then in onCreate we can get the argument for use in this instance.

```java
getArguments().getInt(“userId”, 0);
```

And when we want to create a fragment we can simply call

```java
UserProfileFragment.newInstance(1);
```