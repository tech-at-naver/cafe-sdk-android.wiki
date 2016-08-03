## NAVER Cafe SDKの開始と終了

NAVER Cafe SDKを特定のタブが選択された状態で開始したり、NAVER Cafe SDKを終了します。

### startHome()メソッド

ホームタブが選択された状態でNAVER Cafe SDK画面を開きます。

```java
public static void startHome(Activity activity);
```

startHome()メソッドを実装した例です。

```java
   /**
   * ホームタブで開始する。
   */
  Glink.startHome(activity)
```

### startNotice()メソッド

お知らせタブが選択された状態でNAVER Cafe SDK画面を開きます。

```java
public static void startNotice(Activity activity);
```

startNotice()メソッドを実装した例です。

```java
   /**
   * お知らせタブで開始する。
   */
  Glink.startNotice(activity)
```

### startEvent()メソッド

イベントタブが選択された状態でNAVER Cafe SDKを開始します。

```java
public static void startEvent(Activity activity);
```

startEvent()メソッドを実装した例です。

```java
   /**
   * イベントタブで開始する。
   */
  Glink.startEvent(activity)
```

### startMenu()メソッド

掲示板タブが選択された状態でNAVER Cafe SDK画面を開きます。

```java
public static void startMenu(Activity activity);
```

startMenu()メソッドを実装した例です。

```java
   /**
   * 掲示板タブで開始する。
   */
  Glink.startMenu(activity)
```

### startMenu()メソッド: 特定記事の表示

掲示板タブに特定の記事を表示しNAVER Cafe SDK画面を開きます。

```java
public static void startMenu(Activity activity, int menuId);
```

NAVER Cafe SDK画面の掲示板タブに特定の記事を表示するようにstartMenu()メソッドを実装した例です。

```java
   /**
   * 掲示板タブに特定の記事を表示して開始する。
   */
  Glink.startMenu(activity, 1);
```

### startProfile()メソッド

プロフィールタブが選択された状態でNAVER Cafe SDK画面を開きます。

```java
public static void startProfile(Activity activity);
```

startProfile()メソッドを実装した例です。

```java
   /**
   * プロフィールタブで開始する。
   */
  Glink.startProfile(activity)
```

### startArticle()メソッド

NAVER Cafe SDKを特定の記事で実行します。

```java
public static void startArticle(Activity activity, int articleId);
```

startArticle()メソッドを実装した例です。

```java
   /**
   * 特定の記事で開始する。
   */
  Glink.startArticle(activity, 121);
```

### startWrite() メソッド

掲示板の書き込み画面を開きます。

```java
public static void startWrite(Activity activity, int menuId, String subject, String text);
```

startWrite()メソッドを実装した例です。

```java
   /**
   * 書き込み画面で開始する。
   */
  Glink.startWrite(activity, 1, "title", "text")
```

### startImageWrite() メソッド

画像が添付されている状態で書き込み画面を開きます。

```java
public static void startImageWrite(Activity activity, int menuId, String subject, String text, String imageUri);
```

startImageWrite()メソッドを実装した例です。

```java
   /**
   * 書き込み画面で開始する。
   */
  Glink.startImageWrite(activity, 1, "title", "text", imageUri)
```

### startVideoWrite()メソッド

動画が添付されている状態で書き込み画面を開きます。

```java
public static void startVideoWrite(Activity activity, int menuId, String subject, String text, String videoUri);
```

startVideoWrite()メソッドを実装した例です。

```java
   /**
   * 書き込み画面で開始する。
   */
  Glink.startVideoWrite(activity, 1, "title", "text", videoUri)
```

### stop()メソッド

NAVER Cafe SDK画面を直ちに閉じ、NAVER Cafe SDKを終了します。

```java
public static void stop(final Activity activity);
```

stop()メソッドを実装した例です。

```java
   /**
   * NAVER Cafe SDKを終了する。
   */
  Glink.stop(activity)
```

### isShowGlink()メソッド

NAVER Cafe SDK画面が開いているか確認します。

```java
public static boolean isShowGlink(Activity activity);
```

isShowGlink()メソッドを実装した例です。

```java
   /**
   * NAVER Cafe SDK画面が開いているか確認する。
   */
  Glink.isShowGlink(activity)
```
