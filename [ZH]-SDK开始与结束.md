## NAVER Cafe SDK开始与结束

NAVER Cafe SDK选择特定标签的状态下开始或结束NAVER Cafe SDK。

### startHome()方法

选择主页标签的状态下，打开NAVER Cafe SDK画面。

```java
public static void startHome(Activity activity);
```

以下是startHome()方法的举例。

```java
   /**
   * 通过主页标签开始
   */
  Glink.startHome(activity)
```

### startNotice()方法

选择公告标签的状态下，打开NAVER Cafe SDK画面。

```java
public static void startNotice(Activity activity);
```

以下是startNotice()方法的举例。

```java
   /**
   * 通过公告标签开始
   */
  Glink.startNotice(activity)
```

### startEvent()方法

选择活动标签的状态下，开始NAVER Cafe SDK。

```java
public static void startEvent(Activity activity);
```

以下是startEvent()方法的举例。

```java
   /**
   * 通过活动标签开始
   */
  Glink.startEvent(activity)
```

### startMenu()方法

选择公告栏的状态下，打开NAVER Cafe SDK画面。

```java
public static void startMenu(Activity activity);
```

以下是startMenu()方法的举例。

```java
   /**
   * 通过公告栏标签开始
   */
  Glink.startMenu(activity)
```

### startMenu()方法: 显示指定文章

打开NAVER Cafe SDK画面，让公告栏显示指定文章。

```java
public static void startMenu(Activity activity, int menuId);
```

以下是在NAVER Cafe SDK画面的公告栏标签显示指定文章的startMenu()方法举例。

```java
   /**
   * 在公告栏标签显示指定文章开始
   */
  Glink.startMenu(activity, 1);
```

### startProfile()方法

选择用户信息标签的状态下，打开NAVER Cafe SDK画面。

```java
public static void startProfile(Activity activity);
```

以下是startProfile()方法的举例。

```java
   /**
   * 以用户信息标签开始
   */
  Glink.startProfile(activity)
```

### startArticle()方法

以指定文章运行NAVER Cafe SDK

```java
public static void startArticle(Activity activity, int articleId);
```

以下是startArticle()方法的举例。

```java
   /**
   * 以指定文章立即开始
   */
  Glink.startArticle(activity, 121);
```

### startWrite()方法

打开写文章画面。

```java
public static void startWrite(Activity activity, int menuId, String subject, String text);
```

以下是startWrite()方法的举例。

```java
   /**
   * 开始写文章画面。
   */
  Glink.startWrite(activity, 1, "title", "text")
```

### startImageWrite()方法

在添加图片的状态下，打开写文章画面。

```java
public static void startImageWrite(Activity activity, int menuId, String subject, String text, String imageUri);
```

以下是startImageWrite()方法的举例。

```java
   /**
   * 开始写文章画面
   */
  Glink.startImageWrite(activity, 1, "title", "text", imageUri)
```

### startVideoWrite()方法

在添加视频的状态下，打开写文章画面。

```java
public static void startVideoWrite(Activity activity, int menuId, String subject, String text, String videoUri);
```

以下是startVideoWrite()方法的举例。

```java
   /**
   * 开始写文章画面
   */
  Glink.startVideoWrite(activity, 1, "title", "text", videoUri)
```

### stop()方法

关闭NAVER Cafe SDK画面，结束NAVER Cafe SDK。

```java
public static void stop(final Activity activity);
```

以下是stop()方法的举例。

```java
   /**
   * 结束NAVER Cafe SDK
   */
  Glink.stop(activity)
```

### isShowGlink()方法

确认NAVER Cafe SDK画面是否开启。

```java
public static boolean isShowGlink(Activity activity);
```

以下是isShowGlink()方法的举例。

```java
   /**
   * 确认NAVER Cafe SDK 画面是否开启。
   */
  Glink.isShowGlink(activity)
```
