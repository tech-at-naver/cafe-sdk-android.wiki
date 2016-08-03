## App Scheme处理

游戏中点击NAVER Cafe SDK主屏幕上的标志图像，转到App Scheme运行游戏功能。

> 移动到App Scheme标志图像可在Cafe管理菜单中登记。

转到App Scheme的横幅图片中出现触摸事件时，处理App Scheme的功能可以在setOnClickAppSchemeBannerListener()方法中注册App Scheme监听器(OnClickAppSchemeBannerListener)来呈现。

```java
public static void setOnClickAppSchemeBannerListener( OnClickAppSchemeBannerListener onClickAppSchemeBannerListener);
```

以下是处理App Scheme的setOnClickAppSchemeBannerListener()方法的举例。

```java
// App Scheme 监听器设置
 Glink.setOnClickAppSchemeBannerListener(new Glink.OnClickAppSchemeBannerListener() {
   @Override public void onClickAppSchemeBanner(String appScheme) {
     // 在cafe管理设置的appScheme字符串传递到NAVER Cafe SDK。
        // 呈现处理各个appScheme的代码。
     Toast.makeText(MainActivity.this, appScheme, Toast.LENGTH_LONG).show();
   }
 });
```