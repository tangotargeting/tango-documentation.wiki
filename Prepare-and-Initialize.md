After adding the framework into the project by following the installation guide, modify your source code to finalize the integration:

**1.Tango framework**

*1. Open your project AppDelegate.m file and import the Tango framework*

``` objc
import Tango
import UserNotifications
```

Add UNUserNotificationCenterDelegate in app delegate: 
``` objc
class AppDelegate: UIResponder, UIApplicationDelegate, UNUserNotificationCenterDelegate {}
```

*2. In the `didFinishLaunchingWithOptions`, setup notification delegate and initialize SDK with API key by using `initialize` method.*

``` objc
UNUserNotificationCenter.current().delegate = self

// Initialize with API key
Tango.initialize(tango: "apiKey")
```

*3. After that you should implement the following delegate methods.*
``` objc
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
Tango.application(application, didReceiveRemoteNotification: userInfo)
}

func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
Tango.application(application, didRegisterForRemoteNotificationsWithDeviceToken: deviceToken)
}

func application(_ application: UIApplication, didFailToRegisterForRemoteNotificationsWithError error: Error) {
Tango.application(application, didFailToRegisterForRemoteNotificationsWithError: error)
}

func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any]) {
Tango.application(application, didReceiveRemoteNotification: userInfo)
}

func application(_ application: UIApplication, didRegister notificationSettings: UIUserNotificationSettings) {
Tango.application(application, didRegister: notificationSettings)
}

func application(_ application: UIApplication, didReceive notification: UILocalNotification) {
Tango.application(application, didReceive: notification)
}
```

And for iOS 10 you should also add: 
``` objc
// MARK: UNUserNotificationCenterDelegate Methods

@available(iOS 10.0, *)
func userNotificationCenter(_ center: UNUserNotificationCenter,
didReceive response: UNNotificationResponse,
withCompletionHandler
completionHandler: @escaping () -> Void) {
Tango.userNotificationCenter(center, didReceive: response, withCompletionHandler: completionHandler)
}

@available(iOS 10.0, *)
func userNotificationCenter(_ center: UNUserNotificationCenter, willPresent notification: UNNotification, withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) {
Tango.userNotificationCenter(center, willPresent: notification, withCompletionHandler: completionHandler)
}
```

*4. After initilizing the SDK if you want to add a user to a specific segment you should call  `registerSegments(segments: [String])` method, you can add this whenever you want:*

``` objc
func yourCustomMethod() {
	Tango.registerSegments(segments: ["firstSegment", "secondSegment"])
}
```

__*5. If you are going to use a location campaign you need to add in your plist this key NSLocationAlwaysUsageDescription.*__




**2. TangoRichNotification framework**

*1. After creating the Notification service extension, go to NotificationService class:*
``` objc
import TangoRichNotification
```

*2. In `didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent)` method remove:*
``` objc
if let bestAttemptContent = bestAttemptContent {
	// Modify the notification content here...
	bestAttemptContent.title = "\(bestAttemptContent.title) [modified]"
	contentHandler(bestAttemptContent)
}
```
and add 
``` objc
if let bestAttemptContent = bestAttemptContent {
            TangoRichNotification.setupRichContent(content: bestAttemptContent,  apiKey: "apiKey", completionHandler: { (content) in contentHandler(content)})
}
```

**3. Build and run**
