## 视频录制

通过Cafe小工具的视频录制按键，游戏过程中可以录制游戏画面。

> * 视频录制功能从NAVER Cafe SDK 1.7.0以上开始支持。  
> * 视频录制功能从Android 5.0以上设备开始支持。 

![图片预定](#)

### 访问权限设置

要使用视频录制功能，要在**Androidmanifest.xml**文件添加以下访问权限。

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
```

### 使用视频录制功能

通过setUseVideoRecord()方法，设置是否使用视频录制。

```java
public static void setUseVideoRecord(Activity activity, boolean use);
```

use参数的值设置为`true`，在Cafe小工具显示视频录制按键(默认值: false)。

> 在Android 5.0以下的设备，即使use参数值是`true`，Cafe小工具上也不会显示视频录制按键。

以下是视频录制功能的举例。

```java
/**
 * 决定是否使用视频录制功能。
 */
Glink.setUseVideoRecord(activity, true)
```

### 完成录制委托

完成视频录制时处理操作在setOnRecordFinishListener()方法注册完成录制委托(OnRecordFinishListener)呈现。


```java
public static void setOnRecordFinishListener(OnRecordFinishListener onRecordFinishListener);
```

以下是完成录制委托的举例。

```java
/**
 * 完成录制委托注册
 */
Glink.setOnRecordFinishListener(new Glink.OnRecordFinishListener() {
    @Override public void onRecordFinished(String uri) {
      Glink.startVideoWrite(MainActivity.this, -1, "title", "subject", uri);
    }
  });
```
