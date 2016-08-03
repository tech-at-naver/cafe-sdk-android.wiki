## Connect Game ID with NAVER Cafe ID

Connects user's game ID with NAVER Cafe ID. The list of connected IDs can be found in the Community Settings page.

Use the syncGameUserId() method to implement this functionality.

```java
public static void syncGameUserId(Activity activity, String gameUserId);
```

The following code shows an example of how to connect user's game ID with NAVER Cafe ID.

```java
  /**
   * Connect user's game ID with NAVER Cafe ID.
   */
  Glink.syncGameUserId(activity, "8263821")
```

> **setGameUserId() Method as Deprecated**  
> The setGameUserId() method has been deprecated from the NAVER Cafe SDK 1.7.0.  
> ~~`public static void setGameUserId(Activity activity, String gameUserId, String fieldName);`~~  
