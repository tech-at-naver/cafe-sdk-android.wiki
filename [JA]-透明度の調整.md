## 透明度の調整

NAVER Cafe SDK左側の透明度調整スライダーを使って透明度を調整すると、ゲームをプレイしながらCafeを同時に楽しむことができます。

|透明度|説明|
|---|---|
|アルファ値100%|NAVER Cafe SDKからタッチイベントを渡す。|
|アルファ値100%以下|ゲームからイベントを渡す。|

> 透明度調整機能は、NAVER Cafe SDK 1.4.0以上から対応。  

透明度調整スライダーの使用有無は、setTransparentable()メソッドで設定します。

```java
public static void setTransparentable(Activity activity, boolean isTransparentable);
```

isTransparentableパラメータの値を`true`に設定すると透明度調整スライダーを使用できます。基本値は、true。

透明度調整スライダーを使用するように実装した例です。

```java
  /**
   * 透明度調整スライダーの使用有無を設定する。
*/
Glink.setTransparentable(activity, true)
```

![透明度の調整](https://camo.githubusercontent.com/3ab9f5157591a08f91012f070f6a6955eea2fa15/687474703a2f2f6361666570747468756d62312e7068696e662e6e617665722e6e65742f32303136303231365f3134352f6361666573646b737570706f72745f313435353538353433393336354b443670745f504e472f6f70656e5f74656d706c6574655f56322e312e706e673f747970653d77373430)