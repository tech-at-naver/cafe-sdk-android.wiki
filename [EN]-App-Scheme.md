## Handle App Scheme

You can let the game's functionality execute through an app scheme by tapping a banner image in the NAVER Cafe SDK's Home within the game.

> You can add banner images that are supposed to link to an app scheme in the Community Settings page. 

Write code below to add the app scheme listener (OnClickAppSchemeBannerListener) in the setOnClickAppSchemeBannerListener() method so that the app scheme can be handled when a touch event occurs.

```java
public static void setOnClickAppSchemeBannerListener( OnClickAppSchemeBannerListener onClickAppSchemeBannerListener);
```

The following code shows an example of how to implement the setOnClickAppSchemeBannerListener() method so that the app scheme can be handled. 

```java
// Add app scheme listener.
 Glink.setOnClickAppSchemeBannerListener(new Glink.OnClickAppSchemeBannerListener() {
   @Override public void onClickAppSchemeBanner(String appScheme) {
     // The NAVER Cafe SDK passes the appScheme string added in the Community Setting page.
     // Write code to handle each appScheme.
     Toast.makeText(MainActivity.this, appScheme, Toast.LENGTH_LONG).show();
   }
 });
```