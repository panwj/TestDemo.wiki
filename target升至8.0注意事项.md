## target升至26适配
### 1, Android 8.0 悬浮窗变动

### 问题描述
 
项目开发中有使用到了悬浮窗，近期在往Android O 系统porting，发现悬浮窗不能正常使用，运行出错：
````java
  android.view.WindowManager$BadTokenException: Unable to add window — token android.os.BinderProxy@447a6748 is not valid; is your activity running?
 或者

  android.view.WindowManager$BadTokenException: Unable to add window android.view.ViewRootlmpl$W@40ec8528 -- permission denied for this window
````

### 解决方案

 Android 8.0 除了提供诸多新特性和功能外，还对系统和 API 行为做出了各种变更。其中有些是针对Android 8.0 的应用。官方文档描述如下。

    这些行为变更专门应用于针对 O 平台或更高平台版本的应用。针对 Android8.0 或更高平台版本进行编译，或将 targetSdkVersion设为 Android 8.0 或更高版本的应用开发者必须修改其应用以正确支持这些行为（如果适用）。

    提醒窗口
    使用SYSTEM_ALERT_WINDOW 权限的应用无法再使用以下窗口类型来在其他应用和系统窗口上方显示提醒窗口：
   ·TYPE_PHONE \ 
   ·TYPE_PRIORITY_PHONE \ 
   ·TYPE_SYSTEM_ALERT \ 
   ·TYPE_SYSTEM_OVERLAY \ 
   ·TYPE_SYSTEM_ERROR \ 


    相反，应用必须使用名为 TYPE_APPLICATION_OVERLAY 的新窗口类型。
    使用TYPE_APPLICATION_OVERLAY 窗口类型显示应用的提醒窗口时，请记住新窗口类型的以下特性：

·应用的提醒窗口始终显示在状态栏和输入法等关键系统窗口的下面。

·系统可以移动使用 TYPE_APPLICATION_OVERLAY窗口类型的窗口或调整其大小，以改善屏幕显示效果。
·通过打开通知栏，用户可以访问设置来阻止应用显示使用 TYPE_APPLICATION_OVERLAY 窗口类型显示的提醒窗口。

````java
if (Build.VERSION.SDK_INT>=26) {//8.0新特性
    mWindowParams.type= WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY;
}else{
    mWindowParams.type= WindowManager.LayoutParams.TYPE_SYSTEM_ALERT;
}
````

 如果是在Android4.x的情况，只用在AndroidManifest.xml中添加权限：
<!-- 显示系统窗口权限 -->
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
<!-- 在 屏幕最顶部显示addview-->
<uses-permission android:name="android.permission.SYSTEM_OVERLAY_WINDOW" />

````java
//权限判断
if (Build.VERSION.SDK_INT >= 23) {
    if(!Settings.canDrawOverlays(getApplicationContext())) {
        //启动Activity让用户授权
        Intent intent = new Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION,Uri.parse("package:" + getPackageName()));
        startActivityForResult(intent,10);
        return;
    } else {
        //执行6.0以上绘制代码
    }
} else {
    //执行6.0以下绘制代码
}
````

## 2, 文件分享适配
### 解决方法
````java
分享实现
private void shareAudioFile() {
        String audioPath = mSong.mUrl;
        File file = new File(audioPath);
        Intent intent = new Intent();
        intent.setAction(Intent.ACTION_SEND);
        //判断是否是AndroidN以及更高的版本
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
            intent.setFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION);
            Uri contentUri = FileProvider.getUriForFile(getApplicationContext(), BuildConfig.APPLICATION_ID + ".fileProvider", file);
            //intent.setDataAndType(contentUri, "application/vnd.android.package-archive");
            intent.putExtra(Intent.EXTRA_STREAM, contentUri);
        } else {
            //intent.setDataAndType(Uri.fromFile(file), "application/vnd.android.package-archive");
            intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
            intent.putExtra(Intent.EXTRA_STREAM, Uri.fromFile(file));
        }
        intent.setType("audio/*");
        startActivity(Intent.createChooser(intent, getResources().getString(R.string.share_audio_file)));
        if (mStartFrom != CurrentPage.RECORDER_PAGE) {
            AppUtil.logEvent(this, "detail_share");
        } else {
            AppUtil.logEvent(getApplicationContext(), "lr_detail_share");
        }
    }


在xml文件夹下创建file_paths.xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <external-path path="." name="external_storage_root" />
    <root-path path="." name="acr_root" />
</paths>


在manifest.xml中添加

<!--authorities：app的包名.fileProvider
grantUriPermissions：必须是true，表示授予 URI 临时访问权限
exported：必须是false
resource：中的@xml/file_paths是我们接下来要添加的文件-->
<provider
    android:name="android.support.v4.content.FileProvider"
    android:authorities="call.recorder.automatic.acr.fileProvider"
    android:grantUriPermissions="true"
    android:exported="false">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths" />
</provider>
````

## 3, 适配通知

### 解决方法
````java

给通知添加渠道号

if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    NotificationChannel channel = new NotificationChannel("acr_channel_01", "CallRecorder",
            NotificationManager.IMPORTANCE_HIGH);
    notificationManager.createNotificationChannel(channel);
    builder.setChannelId("acr_channel_01");
}

public static void createNotificationChannel(Context context) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        NotificationManager notificationManager = getNotificationManager(context);
        // 通知渠道的id
        String id = "acr_channel_01";
        // 用户可以看到的通知渠道的名字.
        CharSequence name = "acr_channel_name"/*context.getString(R.string.channel_name)*/;
        // 用户可以看到的通知渠道的描述
        String description = "acr_channel_description"/*context.getString(R.string.channel_description)*/;
        int importance =  NotificationManager.IMPORTANCE_DEFAULT;
        NotificationChannel mChannel = new NotificationChannel(id, name, importance);
        // 配置通知渠道的属性
        mChannel.setDescription(description);
        // 设置通知出现时的闪灯（如果 android 设备支持的话）
        mChannel.enableLights(true);
        mChannel.setLightColor(Color.RED);
        // 设置通知出现时的震动（如果 android 设备支持的话）
        mChannel.enableVibration(true);
        mChannel.setVibrationPattern(new long[]{100, 200, 300, 400, 500, 400, 300, 200, 400});
        //最后在notificationmanager中创建该通知渠道
        notificationManager.createNotificationChannel(mChannel);
    }
}
````

## 4, 设置静音模式

### 问题
android targetSDK >= 24 时设置静音模式（setRingerMode(int ringerMode)）需要添加权限
<uses-permission android:name="android.permission.ACCESS_NOTIFICATION_POLICY"/>

### 解决
从N版本之后，App必须取得勿打扰权限才能使用setRingerMode去更改铃声状态，通过isNotificationPolicyAccessGranted() 可以判断当前是否已经获得这个权限

那么我们怎么获取勿打扰权限呢，API里也有说明：
````java
Request policy access by sending the user to the activity that matches the system intent action ACTION_NOTIFICATION_POLICY_ACCESS_SETTINGS.
````

发送intent进行请求，这个权限的申请和M版本是有区别的，下面给出完整的方案:

1.在Androidmenifest.xml中声明权限

````java
<uses-permission android:name="android.permission.ACCESS_NOTIFICATION_POLICY"/>
````

2.在改变铃声状态前加入权限判断和申请逻辑

````java
NotificationManager notificationManager = (NotificationManager)getApplicationContext.getSystemService(Context.NOTIFICATION_SERVICE);
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N
                && !notificationManager.isNotificationPolicyAccessGranted()) {
                Intent intent = new Intent(Settings.ACTION_NOTIFICATION_POLICY_ACCESS_SETTINGS);
                getApplicationContext().startActivity(intent);
                return;
            }
````

对应的源码解释

````java
frameworks/base/media/java/android/media/AudioManager.java
    /**
     * Sets the ringer mode.
     * <p>
     * Silent mode will mute the volume and will not vibrate. Vibrate mode will
     * mute the volume and vibrate. Normal mode will be audible and may vibrate
     * according to user settings.
     * <p>This method has no effect if the device implements a fixed volume policy
     * as indicated by {@link #isVolumeFixed()}.
     * * <p>From N onward, ringer mode adjustments that would toggle Do Not Disturb are not allowed
     * unless the app has been granted Do Not Disturb Access.
     * See {@link NotificationManager#isNotificationPolicyAccessGranted()}.
     * @param ringerMode The ringer mode, one of {@link #RINGER_MODE_NORMAL},
     *            {@link #RINGER_MODE_SILENT}, or {@link #RINGER_MODE_VIBRATE}.
     * @see #getRingerMode()
     * @see #isVolumeFixed()
     */
    public void setRingerMode(int ringerMode) {
        if (!isValidRingerMode(ringerMode)) {
            return;
        }
        IAudioService service = getService();
        try {
            service.setRingerModeExternal(ringerMode, getContext().getOpPackageName());
        } catch (RemoteException e) {
            throw e.rethrowFromSystemServer();
        }
    }

````

## 5, ConnectivityManager api 26方法变动

### 方法被废弃问题

requestRouteToHost(int networkType, int hostAddress)

Ensure that a network route exists to deliver traffic to the specified host via the specified network interface.

参数

networkType 指定要路由到指定主机的网络的网络类型

hostAddress 路由所需的主机的IP地址

返回

true on success，false on failure


方法被废弃，用反射实现：
````java
requestRouteToHost:

 java.lang.reflect.Method method = connMgr.getClass().getMethod("requestRouteToHost", int.class, int.class);
 bool result = (boolean) method.invoke(connMgr, ConnectivityManager.TYPE_MOBILE_HIPRI, hostInt);
````

````java
stopUsingNetworkFeature:

 java.lang.reflect.Method method = mConnMgr.getClass().getMethod("stopUsingNetworkFeature",
                            int.class, String.class);
 method.invoke(mConnMgr, ConnectivityManager.TYPE_MOBILE, Phone.FEATURE_ENABLE_MMS);
````

````java
startUsingNetworkFeature:

java.lang.reflect.Method method = mConnMgr.getClass().getMethod("startUsingNetworkFeature",
                    int.class, String.class);
(int) method.invoke(mConnMgr, ConnectivityManager.TYPE_MOBILE, Phone.FEATURE_ENABLE_MMS);
````


## 6, service变更

### 问题描述
在android 8.0 service crash

参考链接：https://danke77.github.io/2018/06/09/target-android-o/

因为在android 8.0 google 因性能问题对service做了限制， 后台应用不能通过startService(inetent)方法启动service。
后台服务（如网络下载、数据同步等）会消耗手机的内存和电量，影响性能。如果大量应用都开启了后台服务，会严重影响用户体验。

### 什么是前台应用？

满足以下任意条件的应用被视为处于前台：
1. 具有可见的 Activity
2. 具有前台服务
3. 另一个前台应用关联到该应用，如输入法、壁纸服务、语音服务等

如果以上条件均不满足，应用将被视为处于后台。

### 什么是后台服务限制？

应用在后台期间保留其后台服务的能力将受到限制。如果应用处于后台时调用了 startService() 将会抛出 IllegalStateException，除非：

1. 应用已经处于前台，则可以调用 startService()，不会抛出 IllegalStateException，但一旦进入后台，后台应用将被置于一个临时白名单中，位于白名单中时，应用可以无限制地启动服务，其后台服务也可以运行。但这个时间窗一过，应用进入空闲状态，后台服务就会被销毁（Nexus 5X 8.0 系统上测试不到1分钟）
2. 启动前台服务
3. 绑定服务，即使应用处于后台也不受影响

### 如果 targetSdkVersion < 26，是否可以绕过这些限制？

不可以，即使 targetSdkVersion < 26，用户也可以在 Android O 的设备上选择开启这些限制。

### 解决方案

1. Job Scheduler
2. Foreground Service
3. Firebase Cloud Messaging and Temporary Service Whitelist

### 针对service的解决方案

   首先，我们需要明白，抛出上述异常本身与service是否为前台service无关，而是我们在app处于后台应用时调用了startService()才导致抛出异常。如果当前我们的app是属于前台应用，那么我们调用startService()是不会有任何问题的。

   如果我们必须要在后台启动service时，那么就需要做版本适配，如下：

````java
Intent intent = new Intent();
if (Build.VERSION.SDK_INT >= 26) {
            context.startForegroundService(intent);
} else {
            context.startService(intent);
}

且，要在对应启动的service onStartCommand()方法中调用:

if (Build.VERSION.SDK_INT >= 26) {
            startForeground();
        }
````

   通过如上方法，我们就可以在android 8.0的设备上当app处于后台时仍可以成功启动一个service， 当然，这时启动的service在8.0+设备会有一个通知常驻，成功开启service后，即使我们不再应用内，我们的app也属于前台应用。

### 如果我们的app存在多个常驻service如何解决？

    如果app中存在多个service，我们在startForeground()方法中可以共用一个notification对象，当已经存在notification时，我们只需要通过notify()更新就好，如果notification为自定义通知，会有很多操作，例如sc的通知上就有很多操作，这个不会有任何影响。

````java
 //自定义通知
 public void createScreenRecordNotification() {
        //如果notification对象不存在，则创建
        if (mRecordingNotification == null || mRecordingViews == null) {
            NotificationCompat.Builder builder = new NotificationCompat.Builder(mContext)
                    .setSmallIcon(R.mipmap.ic_logo)
                    .setContentTitle("")
                    .setContentText("")
                    .setContent(createRecordingRemoteViews())
                    .setAutoCancel(false)
                    .setOngoing(true)
                    .setPriority(Notification.PRIORITY_HIGH);
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
                NotificationChannel channel = new NotificationChannel(SC_CHANNEL, "SR",
                        NotificationManager.IMPORTANCE_HIGH);
                getNotificationManager().createNotificationChannel(channel);
                builder.setChannelId(SC_CHANNEL);
            }
            mRecordingNotification = builder.build();
        } else {
            //如果对象已经存在，则更新ui
            refreshRecordingRemoteViews();
        }
        registerEventBus();
        getNotificationManager().notify(NOTIFICATION_RECORDING_ID, mRecordingNotification);
    }
````

## 7, 权限问题

### 申请一个权限，则改组群的权限将不再全部授予

Android O 之前，申请一个子权限(如写外部存储权限)，会自动获取权限组中其他子权限（读外部存储权限）。组内其他子权限可以直接使用，无需申请。
Android O 修复了这个错误。在 Android O 上，申请一个子权限，组内其他子权限不会自动获取，需要再次申请才能使用。但不会弹出系统的权限申请框，将被自动批准。


## 8, 错误

### java.lang.NoClassDefFoundError: Failed resolution of: Lorg/apache/http/ProtocolVersion; Caused by: java.lang.ClassNotFoundException: Didn't find class "org.apache.http.ProtocolVersion"

原因：

https://issuetracker.google.com/issues/79478779

解决办法：

在AndroidManifest.xml文件中<Application>标签里面加入

````java
<uses-library android:name="org.apache.http.legacy" android:required="false"/>
````

## 9, 错误

###  java.lang.SecurityException: Failed to find provider ** for user 0; expected to find a valid ContentProvider for this authority

原因：

target到android8.0之后对ContentResolver.notifyChange() 以及 registerContentObserver(Uri, boolean, ContentObserver)做了限制 

解决办法：

参考：  https://medium.com/@egemenhamutcu/fixing-securityexception-requiring-a-valid-contentprovider-on-android-8-1110d840522

简单来说解决的办法就是创建一个contentprovider，并在AndroidManifest里面注册的provider的authority声明为registerContentObserver中uri的authority就可以了。

````java
<provider
        android:name=".download.DownloadUriProvider"
        android:authorities="${applicationId}"
        android:enabled="true"
        android:exported="false"/>
````

````java
public class DownloadUriProvider extends ContentProvider {
    public DownloadUriProvider() {
    }

    @Override
    public int delete(Uri uri, String selection, String[] selectionArgs) {
        return 0;
    }

    @Override
    public String getType(Uri uri) {
        return null;
    }

    @Override
    public Uri insert(Uri uri, ContentValues values) {
        return null;
    }

    @Override
    public boolean onCreate() {
        return true;
    }

    @Override
    public Cursor query(Uri uri, String[] projection, String selection,
                        String[] selectionArgs, String sortOrder) {
        return null;
    }

    @Override
    public int update(Uri uri, ContentValues values, String selection,
                      String[] selectionArgs) {
        return 0;
    }
}
````

## 10, 错误

### 无法通过“application/vnd.android.package-archive” action安装应用

原因：

targetsdkversion大于25必须声明REQUEST_INSTALL_PACKAGES权限，见官方说明：
REQUEST_INSTALL_PACKAGES

解决办法:

在AndroidManifest中加入

````java
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />
````

## 11, 错误

### java.lang.RuntimeException: Unable to start activity ComponentInfo{xxxActivity}: java.lang.IllegalStateException: Only fullscreen opaque activities can request orientation

原因：

参考： https://zhuanlan.zhihu.com/p/32190223

targetsdk26以上，对于透明主题的activity不能够通过manifest设定android:screenOrientation。

解决办法：

检查报错的Activity是否在AndroidManifest中声明了android:screenOrientation，若有需要将其去除。

以上结论均为亲测后总结，如有疑问欢迎讨论！！！
