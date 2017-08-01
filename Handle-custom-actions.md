Create a BroadcastReceiver that will intercept the actions:

```Java
public class CustomActionReceiver extends BroadcastReceiver {
  private static final String KEY_CTA = "com.tangotargeting.intent.extra.CTA";

  @Override public void onReceive(Context context, Intent intent) {
    String action = intent.getStringExtra(KEY_CTA);
    if (action != null) {
      //DO What you nee
    }
  }
}
```
and declare it in the `AndroidManifest.xml` file:
```xml
<application>
    ...
    <receiver android:name=".CustomActionReceiver">
        <intent-filter>
            <action android:name="com.tangotargeting.intent.action.CUSTOM_CTA"/>
        </intent-filter>
    </receiver>
    ...
</application>
```