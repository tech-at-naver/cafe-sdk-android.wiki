## Cafeウィジェット

Cafeウィジェットは、NAVER Cafe SDKを閉じると画面に自動表示されるウィジェットです。Cafeウィジェットを使えばゲームプレイ中にどこからでもCafeを利用することができます。

> Cafeウィジェットは、NAVER Cafe SDK 1.6.0以上から対応。

![Cafeウィジェット](https://github.com/naver/cafe-sdk-android/raw/master/guide/images/widget_screenshot.gif)
 
### スクリーンショットボタン

Cafeウィジェットからスクリーンショットボタンをタップすると、ゲーム画面のスクリーンショットを撮ることができます。

スクリーンショットボタンをタップしたときに画面を撮る機能は　setOnWidgetScreenshotClickListener()メソッドにウィジェットのスクリーンショットボタンのクリックリスナー(OnWidgetScreenshotClickListener)を登録して実装します。

> ウィジェットスクリーンショットボタンのクリックリスナーは、NAVER Cafe SDK 1.7.0から対応。  

```java
public static void setOnWidgetScreenshotClickListener(Glink.OnWidgetScreenshotClickListener onWidgetScreenshotClickListener);
```

ウィジェットのスクリーンショットボタンのクリックリスナーを実装した例です。

```java
  /**
   * ウィジェットのスクリーンショットボタンのクリックリスナーの設定
   */
  Glink.setOnWidgetScreenshotClickListener(new Glink.OnWidgetScreenshotClickListener() {
      @Override public void onScreenshotClick() {
        //TODO スクリーンショット、NAVER Cafe SDK実行(以下は、sudoコード)
        String uri = screenCapture();
        Glink.startImageWrite(getActivity(), "title", uri);
      }
    });
```

### Cafeウィジェット表示

NAVER Cafe SDKを閉じるときにCafeウィジェットを表示するかどうかは、showWidgetWhenUnloadSdk()メソッドで設定します。

```java
public static void showWidgetWhenUnloadSdk(Activity activity, boolean show);
```

show パラメータの値を`true`に設定するとNAVER Cafe SDKが閉じるときにCafeウィジェットが表示されます(基本値: true)。

Cafeウィジェットを表示するように実装した例です。

```java
  /**
   * NAVER Cafe SDKを閉じるときにCafeウィジェットを表示するかどうか決めます。
   */
  Glink.showWidgetWhenUnloadSdk(activity, true);
```

### Cafeウィジェットの実行

Cafeウィジェットを実行するには、startWidget()メソッドを使用します。

> startWidget()メソッドは、NAVER Cafe SDK 1.7.0から対応。  

```java
public static void startWidget(Activity activity);
```

Cafeウィジェットの実行例を示します。

```java
/**
 * Cafeウィジェットを実行します。
 */
Glink.startWidget(activity);
```

### Cafeウィジェットを閉じる

Cafeウィジェットを閉じるには、stopWidget()メソッドを使用します。

```java
public static void stopWidget(Activity activity)
```

Cafeウィジェットを強制的に閉じる例を示します。
```java
  /**
   * Cafeウィジェットを閉じます。
   */
  Glink.stopWidget(activity);
```

> **setWidgetUse()メソッド**  
> setWidgetUse()メソッドは、NAVER Cafe SDK 1.7.0から削除されています。  
> ~~`public static void setWidgetUse(Activity activity, boolean use);`~~  

