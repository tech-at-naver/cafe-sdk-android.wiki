## Android Studio的运行样品项目

在Android Studio运行NAVER Cafe SDK样品项目的方法如下。

1. 从Android Studio打开**sample/navercafesdk-sample-android-studio**文件夹的项目。
2. 生成项目。
3. 检查在应用程序上NAVER Cafe SDK是否正常运行。

## 项目设置

样品项目中包括运行NAVER Cafe SDK所需的初始化设置与设置应用描述文件。

### NAVER Cafe SDK 初始化

NAVER Cafe SDK 初始化选项，按照以下方式设置主要活动的onCreate()方法。init()方法是NAVER Cafe SDK初始化的方法。

```java
public class MainActivity extends Activity {

  @Override protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    /**
     * 通过Naver账号登陆，使用开发中心接收到的信息，将NAVER Cafe SDK初始化。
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

### 设置应用描述文件

库文件(.arr文件)中包括的**AndroidManifest.xml**文件设置了应用描述文件，因此无需修改**AndroidManifest.xml**，也可运行样品项目。
