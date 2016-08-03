## Run Sample Project in Eclipse

The following steps show you how to run a sample project for the NAVER Cafe SDK in Eclipse.

1. Go to the **sample/navercafesdk-sample-eclipse-master** folder and import the cafeSdk project and the CafeSdkSample project respectively.  
2. Open the Properties dialog box for the cafeSdk project.  
3. In the dialog box, select **Android** and check if **Is Library** is selected. 
![](https://github.com/naver/cafe-sdk-android/raw/master/guide/images/wiki/eclpise_sample1.png) 
4. Open the Properties dialog box for the CafeSdkSample project.  
5. In the dialog box, select **Android**.  
6. Click **Add** under **Library** and the cafeSdk library to the project. 
![](https://github.com/naver/cafe-sdk-android/raw/master/guide/images/wiki/eclpise_sample2.png) 
7. Build the CafeSdkSample project.  
8. Check if the NAVER Cafe SDK is running on your app.

## Configure Project

You need to add settings for app manifest and initialization, which is required to run the NAVER Cafe SDK.

### Configure App Manifest

Add manifest permissions to the **AndroidManifest.xml** file in the sample project as follows:

```xml
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
```

Add activity settings to the **AndroidManifest.xml** file in the sample project as follows:

```xml
    <activity
        android:name="com.nhn.android.naverlogin.ui.OAuthLoginActivity"
        android:screenOrientation="sensorLandscape"
        android:theme="@android:style/Theme.Translucent.NoTitleBar"/>
    <activity
        android:name="com.nhn.android.naverlogin.ui.OAuthLoginInAppBrowserActivity"
        android:screenOrientation="sensorLandscape"
        android:label="OAuth2.0 In-app"/>
    <activity
       android:name="com.naver.glink.android.sdk.ui.VideoPlayActivity"
       android:screenOrientation="sensorLandscape"
       android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen"/>
```

### Initialize the NAVER Cafe SDK

Use the onCreate() method of the main activity to define initialize options for the NAVER Cafe SDK. The init() method is used to initialize the NAVER Cafe SDK.

```java
public class MainActivity extends Activity {

  @Override protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    /**
     * Initialize the NAVER Cafe SDK using information obtained when you registered your application in NAVER Login Developers.
     * You must perform the initialization before you call methods of the Glink class.
     * NAVER Login Developers: https://nid.naver.com/devcenter/main.nhn
     */
    final int cafeId = 28290504;
    final String clientId = "197CymaStozo7X5r2qR5";
    final String clientSecret = "evCgKH1kJL";
    Glink.init(clientId, clientSecret, cafeId);
    ...
}
```

Use the startHome() method to start the NAVER Cafe SDK with the Home tab selected.

```java
Glink.startHome(MainActivity.this);
```
