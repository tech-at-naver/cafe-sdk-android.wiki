## Adjust Transparency

Provides the transparency slider in the upper left corner of the NAVER Cafe SDK screen; this functionality enables users to use game and NAVER Cafe at the same time.

|Transparency|Description|
|---|---|
|Alpha value of 100%|Passing a touch event to the NAVER Cafe SDK|
|Alpha value of less than 100%|Passing a touch event to game|

> This functionality has been supported since 1.4.0 of the NAVER Cafe SDK.  

Use the setTransparentable() method to specify whether this functionality is enabled.

```java
public static void setTransparentable(Activity activity, boolean isTransparentable);
```

If the isTransparentable parameter is set to true, the transparency slider will be enabled (default: true).

The following code shows an example of how to make the transparency slider enabled.

```java
  /**
   * Determine whether the transparency slider is enabled.
*/
Glink.setTransparentable(activity, true)
```

![Adjust Transparency](https://camo.githubusercontent.com/3ab9f5157591a08f91012f070f6a6955eea2fa15/687474703a2f2f6361666570747468756d62312e7068696e662e6e617665722e6e65742f32303136303231365f3134352f6361666573646b737570706f72745f313435353538353433393336354b443670745f504e472f6f70656e5f74656d706c6574655f56322e312e706e673f747970653d77373430)