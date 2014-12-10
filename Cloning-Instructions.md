Things needed:
* [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (tested with [openjdk](http://openjdk.java.net/))
* [Eclipse](https://www.eclipse.org/) 
(tested with [Luna](https://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/lunasr1))
**OR** [Android Studio](http://developer.android.com/sdk/index.html#top): [Instructions to import using Android Studio](https://github.com/LSTS/asa/wiki/Import-using-Android-Studio)
* [Android SDK](http://developer.android.com/sdk/index.html#download)
* [Eclipse Android Plugin](http://developer.android.com/sdk/installing/installing-adt.html)
* Android SDK Packages for the target Android SDK Version.
* Google Play Services
* Google Maps API Key
[Instructions to import using Android Studio](https://github.com/LSTS/asa/wiki/Import-using-Android-Studio)

#### Installing required Android SDK Packages
[Open the Android SDK Manager](http://developer.android.com/tools/help/sdk-manager.html):
<br>
Install the Android API, at the time of writing: Android 5.0(API 21).
<br>
Check Android API Level in 
[AndroidManifest.xml](https://github.com/LSTS/ASA/blob/master/AndroidManifest.xml), 
loook for:
<br>
`<uses-sdk android:minSdkVersion="X" android:targetSdkVersion="Y" />`
<br>
The targetSdkVersion will be used in the build process. That's the one you need to have.
<br>
Make sure to select the **whole folder** of the API Level Required.
<br>
You also need the Google Play Services Lib which you will find under extras.

#### How to import google-play-services_lib project
[Instructions to import using Android Studio](https://github.com/LSTS/asa/wiki/Import-using-Android-Studio)
[Android's website instructions](http://developer.android.com/google/play-services/setup.html)
<br>
In eclipse:
<br>
File->Import...->Android/Existing Android Code Project Into Workspace->Browse...
<br>
find `YourAndroidSDKlocation/sdk/extras/google/google_play_services/libproject/google-play-services_lib/`
<br>
Select All->**mark Copy projects into workspace**->Finish
<br>
You should now see google-play-services_lib in your package explorer as a new project.

#### GoogleMaps API Key
You need to setup your own Google Maps API Key.
<br>
[How to setup account](https://developers.google.com/maps/documentation/android/start#get_an_android_certificate_and_the_google_maps_api_key)
<br>
The SHA-1 Fingerprint can be found in Eclipse:
<br>
Window->Preferences->Android/Build
<br>
Or with command:
`keytool -list -v -keystore  ~/.android/debug.keystore` 
if you haven't set a password, hit enter.
<br>
The package is `pt.lsts.asa`
<br>
After you generate your Google Maps API Key, copy it and paste on 
[res/values/strings.xml](https://github.com/LSTS/ASA/blob/master/res/values/strings.xml), 
look for:
<br>
`<string name="gmapsApiKey">YourGoogleMapsAPIKeyHERE</string>`
<br>

***

##### If problems presist do a clean of all projects:
Project->Clean...->Clean All Projects->OK