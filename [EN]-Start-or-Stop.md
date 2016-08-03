## Start or Stop the NAVER Cafe SDK

Here, we will explain how to start or stop the NAVER Cafe SDK when a certain tab is selected.

### startHome() Method

Starts the NAVER Cafe SDK activity when the Home tab is selected.

```java
public static void startHome(Activity activity);
```

The following code shows an example of how to implement the startHome() method.

```java
   /**
   * Start the SDK with the Home tab selected.
   */
  Glink.startHome(activity)
```

### startNotice() Method

Starts the NAVER Cafe SDK activity when the Notice tab is selected.

```java
public static void startNotice(Activity activity);
```

The following code shows an example of how to implement the startNotice() method.

```java
   /**
   * Start the SDK with the Notice tab selected.
   */
  Glink.startNotice(activity)
```

### startEvent() Method

Starts the NAVER Cafe SDK activity when the Event tab is selected.

```java
public static void startEvent(Activity activity);
```

The following code shows an example of how to implement the startEvent() method.

```java
   /**
   * Start the SDK with the Event tab selected.
   */
  Glink.startEvent(activity)
```

### startMenu() Method

Starts the NAVER Cafe SDK activity when the Menu tab is selected.

```java
public static void startMenu(Activity activity);
```

The following code shows an example of how to implement the startMenu() method.

```java
   /**
   * Start the SDK with the Menu tab selected.
   */
  Glink.startMenu(activity)
```

### startMenu() Method: Display Specific Post

Starts the NAVER Cafe SDK activity when a specific post in the Menu tab is displayed.

```java
public static void startMenu(Activity activity, int menuId);
```

The following code shows an example of how to implement the startMenu() method where a specific post is displayed.

```java
   /**
   * Start the SDK with a specific post in the Menu tab displayed.
   */
  Glink.startMenu(activity, 1);
```

### startProfile() Method

Starts the NAVER Cafe SDK activity when the Profile tab is selected.

```java
public static void startProfile(Activity activity);
```

The following code shows an example of how to implement the startProfile() method.

```java
   /**
   * Start the SDK with the Profile tab.
   */
  Glink.startProfile(activity)
```

### startArticle() Method

Starts the NAVER Cafe SDK activity with a specific post.

```java
public static void startArticle(Activity activity, int articleId);
```

The following code shows an example of how to implement the startArticle() method.

```java
   /**
   * Start the SDK with a specific post.
   */
  Glink.startArticle(activity, 121);
```

### startWrite() Method

Starts a post compose activity.

```java
public static void startWrite(Activity activity, int menuId, String subject, String text);
```

The following code shows an example of how to implement the startWrite() method.

```java
   /**
   * Start a post compose activity.
   */
  Glink.startWrite(activity, 1, "title", "text")
```

### startImageWrite() Method

Starts a post compose activity with an image attachment.

```java
public static void startImageWrite(Activity activity, int menuId, String subject, String text, String imageUri);
```

The following code shows an example of how to implement the startImageWrite() method.

```java
   /**
   * Start a post compose activity.
   */
  Glink.startImageWrite(activity, 1, "title", "text", imageUri)
```

### startVideoWrite() Method

Starts a post compose activity with a video attachment.

```java
public static void startVideoWrite(Activity activity, int menuId, String subject, String text, String videoUri);
```

The following code shows an example of how to implement the startVideoWrite() method.

```java
   /**
   * Start a post compose activity.
   */
  Glink.startVideoWrite(activity, 1, "title", "text", videoUri)
```

### stop() Method

Stops the NAVER Cafe SDK activity and exits the NAVER Cafe SDK.

```java
public static void stop(final Activity activity);
```

The following code shows an example of how to implement the stop() method.

```java
   /**
   * Exit the NAVER Cafe SDK.
   */
  Glink.stop(activity)
```

### isShowGlink() Method

Checks if the NAVER Cafe SDK activity is active.

```java
public static boolean isShowGlink(Activity activity);
```

The following code shows an example of how to implement the isShowGlink() method.

```java
   /**
   * Check if the NAVER Cafe SDK activity is active.
   */
  Glink.isShowGlink(activity)
```
