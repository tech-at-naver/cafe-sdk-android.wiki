## 네이버 카페 SDK 시작과 종료

네이버 카페 SDK를 특정한 탭이 선택된 상태로 시작하거나 네이버 카페 SDK를 종료한다.

### startHome() 메서드

홈 탭이 선택된 상태로 네이버 카페 SDK 화면을 연다.

```java
public static void startHome(Activity activity);
```

다음은 startHome() 메서드를 구현한 예다.

```java
   /**
   * 홈 탭으로 시작
   */
  Glink.startHome(activity)
```

### startNotice() 메서드

공지 사항 탭이 선택된 상태로 네이버 카페 SDK 화면을 연다.

```java
public static void startNotice(Activity activity);
```

다음은 startNotice() 메서드를 구현한 예다.

```java
   /**
   * 공지 사항 탭으로 시작
   */
  Glink.startNotice(activity)
```

### startEvent() 메서드

이벤트 탭이 선택된 상태로 네이버 카페 SDK를 시작한다.

```java
public static void startEvent(Activity activity);
```

다음은 startEvent() 메서드를 구현한 예다.

```java
   /**
   * 이벤트 탭으로 시작
   */
  Glink.startEvent(activity)
```

### startMenu() 메서드

게시판 탭이 선택된 상태로 네이버 카페 SDK 화면을 연다.

```java
public static void startMenu(Activity activity);
```

다음은 startMenu() 메서드를 구현한 예다.

```java
   /**
   * 게시판 탭으로 시작
   */
  Glink.startMenu(activity)
```

### startMenu() 메서드: 특정 게시글 표시

게시판 탭에 특정한 게시글이 보이게 네이버 카페 SDK 화면을 연다.

```java
public static void startMenu(Activity activity, int menuId);
```

다음은 네이버 카페 SDK 화면의 게시판 탭에 특정한 게시글이 보이게 startMenu() 메서드를 구현한 예다.

```java
   /**
   * 게시판 탭에 특정 게시글이 보이게 시작
   */
  Glink.startMenu(activity, 1);
```

### startProfile() 메서드

프로필 탭이 선택된 상태로 네이버 카페 SDK 화면을 연다.

```java
public static void startProfile(Activity activity);
```

다음은 startProfile() 메서드를 구현한 예다.

```java
   /**
   * 프로필 탭으로 시작
   */
  Glink.startProfile(activity)
```

### startArticle() 메서드

네이버 카페 SDK를 특정 게시글로 실행

```java
public static void startArticle(Activity activity, int articleId);
```

다음은 startArticle() 메서드를 구현한 예다.

```java
   /**
   * 특정 게시글로 바로 시작
   */
  Glink.startArticle(activity, 121);
```

### startWrite() 메서드

게시판 글쓰기 화면을 연다.

```java
public static void startWrite(Activity activity, int menuId, String subject, String text);
```

다음은 startWrite() 메서드를 구현한 예다.

```java
   /**
   * 글쓰기 작성 화면 시작
   */
  Glink.startWrite(activity, 1, "title", "text")
```

### startImageWrite() 메서드

이미지가 첨부된 상태로 게시판 글쓰기 화면을 연다.

```java
public static void startImageWrite(Activity activity, int menuId, String subject, String text, String imageUri);
```

다음은 startImageWrite() 메서드를 구현한 예다.

```java
   /**
   * 글쓰기 작성 화면 시작
   */
  Glink.startImageWrite(activity, 1, "title", "text", imageUri)
```

### startVideoWrite() 메서드

동영상이 첨부된 상태로 게시판 글쓰기 화면을 연다.

```java
public static void startVideoWrite(Activity activity, int menuId, String subject, String text, String videoUri);
```

다음은 startVideoWrite() 메서드를 구현한 예다.

```java
   /**
   * 글쓰기 작성 화면 시작
   */
  Glink.startVideoWrite(activity, 1, "title", "text", videoUri)
```

### stop() 메서드

네이버 카페 SDK 화면을 바로 닫고 네이버 카페 SDK를 종료한다.

```java
public static void stop(final Activity activity);
```

다음은 stop() 메서드를 구현한 예다.

```java
   /**
   * 네이버 카페 SDK 종료
   */
  Glink.stop(activity)
```

### isShowGlink() 메서드

네이버 카페 SDK 화면이 열려 있는지 확인한다.

```java
public static boolean isShowGlink(Activity activity);
```

다음은 isShowGlink() 메서드를 구현한 예다.

```java
   /**
   * 네이버 카페 SDK 화면이 열려 있는지 확인한다.
   */
  Glink.isShowGlink(activity)
```
