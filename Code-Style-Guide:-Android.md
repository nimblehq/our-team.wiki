# Best practices in Android development

This style guide is a work in progress and we will add, change, remove elements as soon as we can see better ways to build Android projects. Feedback is welcome

Initially inspired by: https://github.com/futurice/android-best-practices

### Java packages structure

In many situations we need to initialize 3rd party SDKs, register application wide listeners and instantiate application managers or maintain the application global state we strongly recommend to create a `ProjectApplication` class that extends `Application` or `MultidexApplication`.

Android fragments and activities behave like views and controllers hence we group them under the `ui` package. Activities stay at the top-level package and fragments on a sub-package as they are going to be used by activities and are part of the UI and any fragment must be attached to an Activity. The `views` subpackage contains custom elements such as custom buttons, custom text views, custom toggle buttons or other UI elements that could be reused in any of fragments or activities. Adapters use models to populate a UI element but contains mainly UI code / ways to optimize the presentation of data (e.g. classes that extend ArrayAdapter, etc.) so we create a specific sub package.

Application wide classes that don't belong to `ui` or `models` belong to `managers` package for example an AnalyticsManager or a service such as `GcmService` that receives and process google cloud messages would belong to this package in order to keep the Application class or Activities (in case you don't create a custom Application class) as clean as possible. 

Miscellaneous data processing classes, such as "DateUtils", stay in the `utils` package. 

Application wide events that could be intercepted by any other class should go to `events` package as these can be used at an Application, Activity, Fragment and Service level.

The following are the structures of a our typical Android projects:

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
```
com.nimbl3.project
├─ project-library-foobar
├─ app
│  ├─ libs
│  ├─ src
│  │  ├─ androidTest
│  │  │  └─ java
│  │  │     └─ com/nimbl3/project
│  │  ├─ main
│  │  │  ├─ java
│  │  │  │  └─ com/nimbl3/project
│  │  │  ├─ res
│  │  │  └─ AndroidManifest.xml
│  │  └─ staging
│  │      └─ res
│  ├─ build.gradle
│  └─ proguard-rules.pro
├─ build.gradle
├─ phraseapp.yml
├─ settings.gradle
└─ README.md

```

### Libraries

- *[ButterKnife](https://github.com/JakeWharton/butterknife/)* Field and method binding for Android views which uses annotation processing to generate boilerplate code for you.

ButterKnife allows you to remove boilerplate code in the way of findViewById and anonymous click listers. Is really useful to keep the codebase clean and as ButterKnife does the view, resource and listeners injection on compile time, seems ideal as we won't be adding performance overhead.

- *[Gson](https://github.com/google/gson)* is a Java library for converting Objects into JSON and vice-versa via a traditional JSON-POJO data binding. It's a lightweight library. Other alternatives:
[Jackson](http://wiki.fasterxml.com/JacksonHome)
[Json-smart](https://code.google.com/p/json-smart/) and [Boon JSON](https://github.com/RichardHightower/boon/wiki/Boon-JSON-in-five-minutes)

- *[RxAndroid](https://github.com/ReactiveX/RxAndroid)* *[RxJava](https://github.com/ReactiveX/RxJava)* Doing asynchronous and event-based programming on Android. It allows you to observe on event stream and react accordingly. [[0](https://gist.github.com/staltz/868e7e9bc2a7b8c1f754)]. [[1](http://blog.futurice.com/tech-pick-of-the-week-rx-for-net-and-rxjava-for-android)], [[2](http://blog.futurice.com/top-7-tips-for-rxjava-on-android)], [[3](https://gist.github.com/staltz/868e7e9bc2a7b8c1f754)], [[4](http://blog.futurice.com/android-development-has-its-own-swift)].

**Networking, caching, and images.** There are a couple of battle-proven solutions for performing requests to backend servers, which you should use perform considering implementing your own client. Use

- *[Robospice](https://github.com/stephanenicolas/robospice)* RoboSpice is a modular android library that makes writing asynchronous long running tasks easy. It helps to manage caching

- *[Picasso](http://square.github.io/picasso/)* Picasso allows for hassle-free image loading in your application—often in one line of code!

- *[Retrofit](http://square.github.io/retrofit/)* Retrofit turns your REST API into a Java interface.

For JSON API, we can implement Retrofit Converter to convert JSON response. To achieve that, we override fromBody and toBody method to convert from and to JSON then we set this converter to Robospice/Retrofit Request.
 
Other alternatives: 
[Volley](https://android.googlesource.com/platform/frameworks/volley) 

- *[OkHttp](http://square.github.io/okhttp/)* for efficient HTTP requests

The combination of Robospice, Picasso, Retrofit and OkHttp allows to write less verbose applications.

- TODO: Otto vs GreenRobot?

- *[Phraseapp](https://phraseapp.com/docs/guides/bootcamp/what-is-phraseapp/)* is a platform for software translation management whether it’s mobile apps or web software. We use this to finish the work on software localization projects with team.

## Coding Convention
### Resources [WIP]

**Naming.** Follow the convention of prefixing the type, as in `type_foo_bar.xml`. Examples: `fragment_contact_details.xml`, `view_primary_button.xml`, `activity_main.xml`.

**Organizing layout XMLs.** If you're unsure how to format a layout XML, the following convention may help.

- One attribute per line, indented by 4 spaces
- `android:id` as the first attribute always. To name attributes id's we could follow the following convention
`parent_name_{object_type}_id`

- `object_type`: tv for TextView, iv for ImageView 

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
        tools:text="@string/name" />

    <include layout="@layout/reusable_part" />

</LinearLayout>
```

### **Naming**
- Classes: start with Uppercase letter. Example: ClassA, ClassB.
- Android classes: follow the convention of suffixing its type, for example: MainActivity.java , CustomView.java, ChatBoxFragment.java.
- Variable:
 - Non-public, non-static field names start with `m`, for example: **m**Activity, **m**Context...
 - Static field names start with `s`, for example: **s**Preference , **s**UserPreference...
 - Other fields start with a `lower case letter`. Example: numberOfUser, fooBar...
 - Public static final fields (constants) are `ALL_CAPS_WITH_UNDERSCORES`.
 - For Android components var we would prefer to name it with the short name of the component for better and faster readability. For example: m**Tv**Chat, m**Bt**Chat (with Tv is in term of TextView, Bt is in term of Button).
 - Methods: Write short methods name. No official limit, but try to keep methods short and focused.
 - Treat acronyms and abbreviations as words in naming variables, methods, and classes. The names are much more readable:

     | Good           | Bad            |
     | -------------- | -------------- |
     | `XmlHttpRequest` | `XMLHTTPRequest` |
     | `getCustomerId`  | `getCustomerID`  |
     | `String url`     | `String URL`     |
     | `long id`        | `long ID`        |

###**Use Spaces for Indentation**
 - Normally we use 4 space indents for blocks. But when in doubt, just be consistent with the code around (probably using tabs).
 - Keep lines short: there should only be less than 100 characters per line of code except for imports or comments that contain a URLs.

### **Class and Interface declarations**
**Declaration**
- No space between class name and the parenthesis “(“ starting its parameter list
- Open brace “{” appears at the end of the same line
- Closing brace “}” starts a line by itself indented to match its corresponding opening statemen

**Define fields in standard places**
- Define fields either at the top of the file or immediately before the methods that use them.

**Use Standard Brace Style**
- Opening braces do not go on their own line; they go on the same line as the code before them.

**Example**
```
class MyClass {
    private int func() {
       private int mTips = 1;
        if (something) {
            // ...
        } else if (somethingElse) {
            // ...
        } else {
            // ...
        }
    }
}
```

### **Comment Formats**
- Block comments are used to provide descriptions of files, methods, data structures and algorithms. Example:
```
/**
 * Block of comments
 */
```

- Using [JavaDoc Standard Comments](http://www.oracle.com/technetwork/articles/java/index-137868.html) for the copyrights, explanation or usage of a class or an interface does. Example:
```
/*
* Copyright (C) 2010 The Android Open Source Project
*
* Licensed under the Apache License, Version 2.0 (the "License");
* you may not use this file except in compliance with the License.
* You may obtain a copy of the License at
*
* http://www.apache.org/licenses/LICENSE-2.0
*
* Unless required by applicable law or agreed to in writing, software
* distributed under the License is distributed on an "AS IS" BASIS,
* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
* See the License for the specific language governing permissions and
* limitations under the License.
*/
```
- Short comments can appear on a single line indented to the level of the code that follows. 
- Very short comments can appear on the same line as the code they describe
- The `//` comment delimiter can comment out a complete line or only a partial line.
- Use `TODO` comments for code that is temporary, a short-term solution, or good-enough but not perfect and need to be refactored later.

### **Logging**
System.out.println() (or printf() for native code) should never be used. System.out and System.err get redirected to /dev/null, so your print statements will have no visible effects. Instead, use android.util.Log with Log.d( ) or Log.e( )..

### **Be Consistent**
If you're editing code, take a few minutes to look at the code around you and determine its style. If they use spaces around their if clauses, you should too.

### Activities and Fragments
**Activity**
- To call an Activity, we are using the treatment of putting a `public static void show()` method. Example:
```
public class MainActivity extends Activity {
public static void show(Context ctx) {
		Intent intent = new Intent(ctx, MainActivity.class);
		ctx.startActivity(intent);
	}
...
}
```
Then to call this Activity to showing up from another:
```
MainActivity.show();
```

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

### Android 6 with API 23+
- When developing application that need User Location, User's Contact list..., always checking for Runtime Permission to avoid providing regression issues. See [Requesting Permissions at Run Time](http://developer.android.com/training/permissions/requesting.html)