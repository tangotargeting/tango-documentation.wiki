Tango Targeting SDK requires at least Android 4.0.1.

### 1. Add maven repository to your root ```build.gradle```

```groovy
buildscript {
    repositories {
        ...
        maven { url 'https://maven.tangotargeting.com/repository/maven-public' }
        ...
    }
}

allprojects {
    repositories {
        ...
        maven { url 'https://maven.tangotargeting.com/repository/maven-public' }
        ...
    }
}
```

### 2. Downdload via Gradle:

In your app's ``build.gradle`` file add the following dependency.

```groovy
compile ('com.tangotargeting:tango:2.0.0') {
	transitive = true;
}
```

### 3. In `AndroidManifest.xml`, add the `meta-data` containing your Tango API key:
```xml
<application>
    ...
 	<meta-data
        android:name="tango_api_key"
        android:value="API_KEY"/>
    ...
</application>
```
<span class="tango_hide">
You can find your Company API key by visiting the integration page inside the console of your Tango dashboard.
</span>

### 3. Add Firebase to your project

Tango uses FCM to send real-time campaigns to devices. You have to add Firebase to your project by following the instructions [here][3].

After you have successfully integrated Firebase, copy the FCM **Server key** and **Sender Id** from here: 

![FCM Server Key and Sender Id location](https://github.com/tangotargeting/tango-documentation/blob/master/fcm-server-key-location.png?raw=true)

Then go to Tango Console and add them to your app.

![Tango Server Key and Sender Id location](https://github.com/tangotargeting/tango-documentation/blob/master/tango-server-key-location.png?raw=true)

Hit the **Update** button.

### 4. Permissions

Tango SDK relies on the following permissions:

```xml
<!-- Runtime permissions-->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>

<!--Normal permissions-->
<uses-permission android:name="com.android.browser.permission.READ_HISTORY_BOOKMARKS"/>
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
```

You do not need to add these permissions to your Android Manifest file. However, if your ` targetSdkVersion` is higher than **22** you will need to request the `android.permission.ACCESS_FINE_LOCATION` and `android.permission.READ_EXTERNAL_STORAGE` permissions at runtime, whenever you think is most suitable for the user. [Here][4] is how to request a persmission at runtime.

There are open-source libraries that can help you manage runtime permissions. Some examples include [Dexter][5] or annotation based [PermissionDispatcher][6].

## You are ready to go!

At this point you should be able to use Tango with most of its functionality. The following step is for enabling handling custom triggered campaigns' actions.

## Test

To test if the installation succeeded you should enter the Tango Targeting account then create and activate some campaigns. The easiest way is to create a real-time campaign but it pays off to test all campaigns as some of them have specific needs(like location permissions). Also, if a campaign doesn't trigger it is possible it did not reach the device yet as the synchronization happens approximately every ten minutes. To go around this, you could simply restart the application and a synchronization will immediately trigger. Note that real-time campaigns don't need any synchronization to work. 

[[Handle custom actions]] ▶

 [1]: http://tangotargeting.com
 [2]: https://app.tangotargeting.com/integration/android
 [3]: https://firebase.google.com/docs/android/setup
 [4]: https://developer.android.com/training/permissions/requesting.html#perm-check
 [5]: https://github.com/Karumi/Dexter
 [6]: https://github.com/hotchemi/PermissionsDispatcher