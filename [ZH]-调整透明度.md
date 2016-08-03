## 调整透明度

使用NAVER Cafe SDK左上方的调整透明度滑块调整透明度，可以同时使用游戏和cafe。

|透明度|说明|
|---|---|
|Alpha值 100%|使用NAVER Cafe SDK传达触摸活动|
|Alpha值 100% 以下|通过游戏传达活动事件|

> 调整透明度功能从NAVER Cafe SDK 1.4.0以上开始支持。  

是否使用调整透明度滑块，通过setTransparentable()方法设置。

```java
public static void setTransparentable(Activity activity, boolean isTransparentable);
```

isTransparentable参数的值设置为`true`，就可以使用调整透明度滑块(默认值: true)。
以下是调整透明度滑块使用举例。


```java
  /**
   *  设置是否使用调整透明度滑块。
*/
Glink.setTransparentable(activity, true)
```

![调整透明度](https://camo.githubusercontent.com/3ab9f5157591a08f91012f070f6a6955eea2fa15/687474703a2f2f6361666570747468756d62312e7068696e662e6e617665722e6e65742f32303136303231365f3134352f6361666573646b737570706f72745f313435353538353433393336354b443670745f504e472f6f70656e5f74656d706c6574655f56322e312e706e673f747970653d77373430)