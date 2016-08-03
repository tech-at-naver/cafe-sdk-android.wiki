## Android Studio에서 샘플 프로젝트 실행

네이버 카페 SDK의 샘플 프로젝트를 Android Studio에서 실행하는 방법은 다음과 같다.

1. **sample/navercafesdk-sample-android-studio** 폴더 안의 프로젝트를 Android Studio에서 연다
2. 프로젝트를 빌드한다.
3. 앱에서 네이버 카페 SDK가 정상적으로 실행되는 것을 확인한다.

## 프로젝트 설정

샘플 프로젝트에는 네이버 카페 SDK 실행에 필요한 초기화 설정과 앱 매니페스트 설정이 포함돼 있다.

### 네이버 카페 SDK 초기화

네이버 카페 SDK 초기화 옵션은 다음과 같이 메인 액티비티의 onCreate() 메서드에 설정한다. init() 메서드는 네이버 카페 SDK 초기화하는 메서드다.

```java
public class MainActivity extends Activity {

  @Override protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    /**
     * 네이버 아이디로 로그인 개발자 센터에서 받은 정보로 네이버 카페 SDK를 초기화한다.
     * Glink 클래스의 다른 메서드를 호출하기 전에 반드시 초기화를 먼저 해야 한다.
     * 개발자 센터 주소: https://nid.naver.com/devcenter/main.nhn
     */
    final int cafeId = 28290504;
    final String clientId = "197CymaStozo7X5r2qR5";
    final String clientSecret = "evCgKH1kJL";
    Glink.init(clientId, clientSecret, cafeId);
    ...
}
```

startHome() 메서드는 홈 탭이 선택된 상태로 네이버 카페 SDK를 시작하는 메서드다.

```java
Glink.startHome(MainActivity.this);
```

### 앱 매니페스트 설정

라이브러리 파일(.arr 파일)에 포함된 **AndroidManifest.xml** 파일에 앱 매니페스트가 설정돼 있어 **AndroidManifest.xml** 파일을 수정하지 않아도 샘플 프로젝트를 실행할 수 있다.

