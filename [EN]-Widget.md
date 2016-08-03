## Cafe Widget

The Cafe widget appears when the NAVER Cafe SDK is closed. With this, users can use the NAVER Cafe features anywhere within the game.

> The Cafe widget has been supported since 1.6.0 of the NAVER Cafe SDK.  

![Cafe Widget](https://github.com/naver/cafe-sdk-android/raw/master/guide/images/widget_screenshot.gif)
 
### Screen Capture Button

The Cafe widget offers a screen capture button so that users can capture game screens.

Use the setOnWidgetScreenshotClickListener() method to add the listener (OnWidgetScreenshotClickListener) so that this functionality can be implemented.

> This listener has been supported since 1.7.0 of the NAVER Cafe SDK.  

```java
public static void setOnWidgetScreenshotClickListener(Glink.OnWidgetScreenshotClickListener onWidgetScreenshotClickListener);
```

The following code shows an example of how to implement this listener.

```java
  /**
   * Add listener for clicking the screen capture button on widget.
   */
  Glink.setOnWidgetScreenshotClickListener(new Glink.OnWidgetScreenshotClickListener() {
      @Override public void onScreenshotClick() {
        //TODO: Capture screen and execute the NAVER Cafe SDK. (sudo code below)
        String uri = screenCapture();
        Glink.startImageWrite(getActivity(), "title", uri);
      }
    });
```

### Display Cafe Widget

Use the showWidgetWhenUnloadSdk() method to specify whether the Cafe widget appears when the NAVER Cafe SDK is closed.

```java
public static void showWidgetWhenUnloadSdk(Activity activity, boolean show);
```

If the show parameter is set to true, the Cafe widget will appear when the NAVER Cafe SDK is closed (default: true).

The following code shows an example of how to make the Cafe widget appear.

```java
  /**
   * Determine whether the Cafe widget appears when the NAVER Cafe SDK is closed.
   */
  Glink.showWidgetWhenUnloadSdk(activity, true);
```

### Start Cafe Widget

Use the startWidget() method to start the Cafe widget.

> The startWidget() method has been supported since 1.7.0 of the NAVER Cafe SDK.  

```java
public static void startWidget(Activity activity);
```

The following code shows an example of how to start the Cafe widget.

```java
/**
 * Start the Cafe widget.
 */
Glink.startWidget(activity);
```

### Stop Cafe Widget

Use the stopWidget() method to stop the Cafe widget.

```java
public static void stopWidget(Activity activity)
```

The following code shows an example of how to force stop the Cafe widget.

```java
  /**
   * Stop the Cafe widget.
   */
  Glink.stopWidget(activity);
```

> **setWidgetUse() Method as Deprecated**  
> The setWidgetUse() method has been supported from the NAVER Cafe SDK 1.7.0.  
> ~~`public static void setWidgetUse(Activity activity, boolean use);`~~  

