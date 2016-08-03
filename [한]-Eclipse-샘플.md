###제공된 샘플 실행해보기

1. sample/navercafesdk-sample-eclipse-master 폴더 안에 cafeSdk 프로젝트와 CafeSdkSample 프로젝트 2개가 있습니다. 
이클립스에서 각각의 프로젝트로 import합니다.

2. cafeSdk 프로젝트의 Properties를 엽니다. 아래 사진과 같이 Is Library가 checked인지 확인합니다.

  ![](https://github.com/naver/cafe-sdk-android/blob/master/guide/images/wiki/eclpise_sample1.png)

3. ​CafeSdkSample 프로젝트의 Properties를 엽니다. 그리고 android탭으로 이동하여 아래 사진처럼 add를 통하여 cafeSdk 라이브러리를 추가합니다.

  ![](https://github.com/naver/cafe-sdk-android/blob/master/guide/images/wiki/eclpise_sample2.png)

4. CafeSdkSample 프로젝트를 빌드합니다. 정상적으로 실행되는 것을 확인하시면 됩니다.

-------

###Sample 프로젝트 설정

* Sample 프로젝트를 새로 작성 시 필요한 정보를 기술합니다. (제공되는 샘플 프로젝트에는 이미 설정이 다 되어 있습니다.)

**1. AndroidManifest.xml 설정**

필요한 퍼미션
```xml
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
```

필요한 activity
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


-

**2. 카페 SDK 사용을 위하여 init을 합니다.**

MainActivity의 onCreate에서 init 실행
```java
public class MainActivity extends Activity {

  @Override protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    /**
     * "네아로 개발자 센터"에서 받은 정보로 SDK를 초기화 합니다.
     * Glink의 다른 메소드를 호출하기 전에 반드시 초기화를 먼저해야 합니다.
     * 개발자 센터 주소: https://nid.naver.com/devcenter/main.nhn
     */
    final int cafeId = 28290504;
    final String clientId = "197CymaStozo7X5r2qR5";
    final String clientSecret = "evCgKH1kJL";
    Glink.init(clientId, clientSecret, cafeId);
    ...
}
```

-

**3. startHome을 통하여 CAFE SDK 실행**
```java
Glink.startHome(MainActivity.this);
```

