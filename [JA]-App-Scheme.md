## App Schemeの処理

ゲーム内でNAVER Cafe SDKのホームのバナー画像をタップすると、App Schemeに移動しゲーム機能を実行させることができます。

> App Schemeに移動するバナーはCafe管理メニューで登録します。 

App Schemeに移動するバナーにタッチイベントが発生した場合、App Schemeを処理する機能は、setOnClickAppSchemeBannerListener()メソッドでApp Schemeリスナー(OnClickAppSchemeBannerListener)を登録して実装します。

```java
public static void setOnClickAppSchemeBannerListener( OnClickAppSchemeBannerListener onClickAppSchemeBannerListener);
```

次は、App Schemeを処理するようにsetOnClickAppSchemeBannerListener()メソッドを実装した例です。

```java
// App Schemeリスナー設定
 Glink.setOnClickAppSchemeBannerListener(new Glink.OnClickAppSchemeBannerListener() {
   @Override public void onClickAppSchemeBanner(String appScheme) {
     // Cafe管理で設定したappScheme文字列をNAVER Cafe SDKから渡します。
     // 各appSchemeを処理するコードを実装します。
     Toast.makeText(MainActivity.this, appScheme, Toast.LENGTH_LONG).show();
   }
 });
```