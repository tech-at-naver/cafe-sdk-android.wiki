## Eclipseでサンプルプロジェクトを実行する

NAVER Cafe SDKのサンプルプロジェクトをEclipseで実行する方法は、以下のとおりです。

1. **sample/navercafesdk-sample-eclipse-master** フォルダ内のcafeSdkプロジェクトとCafeSdkSampleプロジェクトをEclipseに取り込みます。  
2. cafeSdkプロジェクトのプロパティダイアログボックスを開きます。  
3. **Properties for cafeSdk**ダイアログボックスのタイプリストから**Android**を選択し、**Is Library**が選択されているか確認します。  
![](https://github.com/naver/cafe-sdk-android/raw/master/guide/images/wiki/eclpise_sample1.png) 
4. CafeSdkSampleプロジェクトのプロパティダイアログボックスを開きます。  
5. **Properties for CafeSdkSample**ダイアログボックスのタイプリストから**Android**を選択します。  
6. **Library**で**Add**をクリックし、cafeSdkライブラリを追加します。  
![](https://github.com/naver/cafe-sdk-android/raw/master/guide/images/wiki/eclpise_sample2.png) 
7. CafeSdkSampleプロジェクトをビルドします。  
8. アプリでNAVER Cafe SDKが正常に実行されることを確認します。

## プロジェクト設定

NAVER Cafe SDK実行に必要なアプリマニフェストの設定と初期化設定を追加します。

### アプリマニフェスト設定

サンプルプロジェクトの**AndroidManifest.xml**ファイルに、以下のようにアクセス権限の設定を追加します。

```xml
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
```

サンプルプロジェクトの**AndroidManifest.xml**ファイルに、以下のようにアクティビティ設定を追加します。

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

### NAVER Cafe SDK初期化

NAVER Cafe SDK初期化オプションは、以下のようにメインアクティビティのonCreate()メソッドに設定します。init()メソッドは、NAVER Cafe SDK初期化を行うメソッドです。

```java
public class MainActivity extends Activity {

  @Override protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    /**
     * NAVER Loginデベロッパーセンターから取得した情報を使ってNAVER Cafe SDKの初期化を行います。
     * Glinkクラスの他のメソッドを呼び出す前に必ず初期化を行わなければなりません。
     * デベロッパーセンター: https://nid.naver.com/devcenter/main.nhn
     */
    final int cafeId = 28290504;
    final String clientId = "197CymaStozo7X5r2qR5";
    final String clientSecret = "evCgKH1kJL";
    Glink.init(clientId, clientSecret, cafeId);
    ...
}
```

startHome()メソッドは、ホームタブが選択された状態でNAVER Cafe SDKを開始するメソッドです。

```java
Glink.startHome(MainActivity.this);
```
