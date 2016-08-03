## App Scheme 처리

게임에서 네이버 카페 SDK의 홈 화면에 나오는 배너 이미지를 누르면 App Scheme으로 이동해 게임 기능을 실행하게 할 수 있다.

> App Scheme으로 이동할 배너 이미지는 카페 관리 메뉴에서 등록한다.  

App Scheme으로 이동하는 배너 이미지에 터치 이벤트가 일어났을 때 App Scheme을 처리하는 기능은 setOnClickAppSchemeBannerListener() 메서드에 App Scheme 리스너(OnClickAppSchemeBannerListener)를 등록해 구현한다.

```java
public static void setOnClickAppSchemeBannerListener( OnClickAppSchemeBannerListener onClickAppSchemeBannerListener);
```

다음은 App Scheme을 처리하도록 setOnClickAppSchemeBannerListener() 메서드를 구현한 예다.

```java
// App Scheme 리스너 설정
 Glink.setOnClickAppSchemeBannerListener(new Glink.OnClickAppSchemeBannerListener() {
   @Override public void onClickAppSchemeBanner(String appScheme) {
     // 카페 관리에서 설정한 appScheme 문자열을 네이버 카페 SDK에서 넘겨준다.
     // 각 appScheme을 처리하는 코드를 구현한다.
     Toast.makeText(MainActivity.this, appScheme, Toast.LENGTH_LONG).show();
   }
 });
```