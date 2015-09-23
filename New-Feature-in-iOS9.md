# **iOS9**
this is an interesting part of a lot of change in iOS9. you can see a full part of a change in this [What's New in iOS9](https://developer.apple.com/library/prerelease/ios/releasenotes/General/WhatsNewIniOS/Articles/iOS9.html)

* Multitasking Enhancements for iPad
This feature is about iPad can be run two app in the same screen as the same time
[Adopting Multitasking Enhancements on iPad](https://developer.apple.com/library/prerelease/ios/documentation/WindowsViews/Conceptual/AdoptingMultitaskingOniPad/index.html#//apple_ref/doc/uid/TP40015145-CH3-SW1)

![](http://i.imgur.com/Nqz1ask.png?1)
* 3D Touch
3D Touch is a new feature of UITouch and in iOS9.1 it support an Apple Pencil.
Now UITouch have more feature for detect which type of touch by UITouchType, UITouch can detect a force of touch by force value. by the way the force of the touch support on some devices
  * [Adopting 3D Touch on iPhone](https://developer.apple.com/library/prerelease/ios/documentation/UserExperience/Conceptual/Adopting3DTouchOniPhone/)

  * for new feature of 3DTouch iOS9 Provide a new feature ApplicationShortcuts

  * ![](http://i.imgur.com/NDzD36N.png?1)

  * so we can implement that by following guide line of Apple 

    * [Sample Code](https://developer.apple.com/library/ios/samplecode/ApplicationShortcuts/Introduction/Intro.html)

    * [UITouch Class Ref.](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UITouch_Class/index.html)
    * [UIApplicationShortcutItem](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIApplicationShortcutItem_class/#//apple_ref/doc/uid/TP40016501-CH1-SW8)

    * [UIMutableApplicationShortcutItem](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIMutableApplicationShortcutItem_class/)

    * [UIApplicationShortcutIcon](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIApplicationShortcutIcon_Class/)


* Support for Right-to-Left Languages
iOS9 can automatic flip the UI for Arabic language
  * [Supporting Right-to-Left Languages](https://developer.apple.com/library/prerelease/ios/documentation/MacOSX/Conceptual/BPInternational/SupportingRight-To-LeftLanguages/SupportingRight-To-LeftLanguages.html#//apple_ref/doc/uid/10000171i-CH17-SW1)

![](http://i.imgur.com/8lAJNR1.png)

* UIStackView
this is a new ui element from apple it's work like and list view of Android. you set alignment vertical or horizontal

  * [UIStackView](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UIStackView_Class_Reference/)

![](http://i.imgur.com/0t49RI5.png)

* MapKit Framework
in iOS9 MapKit can estimate ETA to destination and now can fully customise an Annotations instead of add subview into annotation
  * [MKETAResponse](https://developer.apple.com/library/ios/documentation/MapKit/Reference/MKETAResponse_class/index.html#//apple_ref/occ/cl/MKETAResponse)


* App Transport Security
  * [App Transport Security Technote](https://developer.apple.com/library/prerelease/ios/technotes/App-Transport-Security-Technote/)