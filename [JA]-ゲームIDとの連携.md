## ゲームIDとの連携

ユーザーのゲームIDとNAVER Cafe IDを連携して管理することができます。連携されたゲームIDとNAVER Cafe IDのリストは、Cafe管理メニューで確認できます。

ゲームIDをNAVER Cafe IDと連携するには、syncGameUserId() メソッドを使用します。

```java
public static void syncGameUserId(Activity activity, String gameUserId);
```

ゲームIDとCafe IDを連携する例を示します。

```java
  /**
   * ゲームIDとCafe IDを連携する。
   */
  Glink.syncGameUserId(activity, "8263821")
```

> **setGameUserId()メソッド**  
> setGameUserId()メソッドはNAVER Cafe SDK 1.7.0以降から削除されています。   
> ~~`public static void setGameUserId(Activity activity, String gameUserId, String fieldName);`~~  
