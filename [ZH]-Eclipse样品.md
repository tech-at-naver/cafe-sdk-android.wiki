## Eclipse的运行样品项目

在Eclipse运行NAVER Cafe SDK样品项目的方法如下

1. 各自从Eclipse装入**sample/navercafesdk-sample-eclipse-master**文件夹中cafeSdk项目和CafeSdkSample项目。  
2. 打开cafeSdk项目的项目属性对话框。  
3. 在**Properties for cafeSdk**对话框类型列表选择**Android**，并检查是否已选**Is Library**。  
![](https://github.com/naver/cafe-sdk-android/raw/master/guide/images/wiki/eclpise_sample1.png) 
4. 打开CafeSdkSample项目的项目属性对话框。  
5. 在**Properties for CafeSdkSample**对话框的类型列表中选择**Android**。  
6. 在**Library**点击**Add**，添加cafeSdk库。
![](https://github.com/naver/cafe-sdk-android/raw/master/guide/images/wiki/eclpise_sample2.png) 
7. 生成CafeSdkSample项目。  
8. 检查应用程序里NAVER Cafe SDK是否运行正常。

## 项目设置

添加运行NAVER Cafe SDK所需设置应用描述文件和初始化设置。

### 设置应用描述文件

在样品项目的**AndroidManifest.xml**文件添加以下访问权限设置。

```xml
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
```

在样品项目的**AndroidManifest.xml**文件添加以下活动设置。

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

### NAVER Cafe SDK 初始化

NAVER Cafe SDK初始化设置以下列方式在主要活动的onCreate()方法进行设置。init()方法是NAVER Cafe SDK初始化方法。

```java
public class MainActivity extends Activity {

  @Override protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    /**
     * 使用Naver账号登录，通过从开发者中心获取的信息对NAVER Cafe SDK进行初始化。
     * 呼叫Glink其他方法前，必须要初始化。
     * 开发者中心: https://nid.naver.com/devcenter/main.nhn
     */
    final int cafeId = 28290504;
    final String clientId = "197CymaStozo7X5r2qR5";
    final String clientSecret = "evCgKH1kJL";
    Glink.init(clientId, clientSecret, cafeId);
    ...
}
```

startHome()方法是选择主页标签的状态下开始NAVER Cafe SDK的方法。

```java
Glink.startHome(MainActivity.this);
```
