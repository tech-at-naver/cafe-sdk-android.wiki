## Android Studioでサンプルプロジェクトを実行する

NAVER Cafe SDKのサンプルプロジェクトをAndroid Studioで実行する方法は、以下のとおりです。

1. **sample/navercafesdk-sample-android-studio** フォルダ内のプロジェクトをAndroid Studioで開きます。
2. プロジェクトをビルドします。
3. アプリでNAVER Cafe SDKが正常に実行されることを確認します。

## プロジェクト設定

サンプルプロジェクトにはNAVER Cafe SDKの実行に必要な初期化設定とアプリのマニフェスト設定が含まれています。

### NAVER Cafe SDKの初期化

NAVER Cafe SDKの初期化オプションは、以下のようにメインアクティビティのonCreate()メソッドで設定します。init()メソッドはNAVER Cafe SDKを初期化するメソッドです。

```java
public class MainActivity extends Activity {

  @Override protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    /**
     * NAVER Loginデベロッパーセンターから取得した情報でNAVER Cafe SDKの初期化を行います。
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

###アプリマニフェストの設定

ライブラリファイル(.arrファイル)に含まれている**AndroidManifest.xml**ファイルにアプリのマニフェストが設定されており、**AndroidManifest.xml** ファイルを修正しなくてもサンプルプロジェクトを実行することができます。

