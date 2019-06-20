### 1. 设备唯一标识符的获取问题

问题原因：

    ((TelephonyManager) getActivity().getSystemService(Context.TELEPHONY_SERVICE)).getDeviceId()
获得设备ID，会返回空值(targetSDK<=P)或者报错(targetSDK==Q)。且官方所说的READ_PRIVILEGED_PHONE_STATE权限只提供给系统app，所以这个方法算是废了。
 
解决方案：

    由于唯一标识符权限的更改会导致android.os.Build.getSerial()返回unknown,但是由于m_szDevIDShort是由硬件信息拼出来的，所以仍然保证了UUID的唯一性和持久性。参考代码如下：

````java

public static String getUUID() {

String serial = null;

String m_szDevIDShort = "35" +

Build.BOARD.length() % 10 + Build.BRAND.length() % 10 +

Build.CPU_ABI.length() % 10 + Build.DEVICE.length() % 10 +

Build.DISPLAY.length() % 10 + Build.HOST.length() % 10 +

Build.ID.length() % 10 + Build.MANUFACTURER.length() % 10 +

Build.MODEL.length() % 10 + Build.PRODUCT.length() % 10 +

Build.TAGS.length() % 10 + Build.TYPE.length() % 10 +

Build.USER.length() % 10; //13 位

try {

if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {

serial = android.os.Build.getSerial();

} else {

serial = Build.SERIAL;

}

//API>=9 使用serial号

return new UUID(m_szDevIDShort.hashCode(), serial.hashCode()).toString();

} catch (Exception exception) {

//serial需要一个初始化

serial = "serial"; // 随便一个初始化

}

//使用硬件信息拼凑出来的15位号码

return new UUID(m_szDevIDShort.hashCode(), serial.hashCode()).toString();

}

````

### 2. 前台服务

抛出 SecurityException 异常：

````java
Caused by: java.lang.SecurityException: Permission Denial: 
startForeground from pid=6175, uid=10189 requires android.permission.FOREGROUND_SERVICE
````

问题原因：

    在 Android 9.0 中，应用在使用前台服务之前必须先申请 FOREGROUND_SERVICE 权限，否则就会抛出 SecurityException 异常。


解决方案：

在 AndroidManifest文件中加入：
````java
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
````

### 3. 不允许共享webview数据目录

    应用程序不能再跨进程共享单个WebView数据目录。如果您的应用有多个使用WebView，CookieManager或android.webkit包中的其他API的进程，则当第二个进程调用WebView方法时，您的应用将崩溃。


### 4. SELinux 禁止访问应用的数据目录

    系统强制每个应用的 SELinux 沙盒对每个应用的私有数据目录强制执行逐个应用的 SELinux 限制。现在，不允许直接通过路径访问其他应用的数据目录。应用可以继续使用进程间通信 (IPC) 机制（包括通过传递 FD）共享数据


### 5. 限制访问通话记录

* Android 9.0 引入 CALL_LOG 权限组并将 READ_CALL_LOG、WRITE_CALL_LOG 和 PROCESS_OUTGOING_CALLS 权限移入该组。 在之前的 Android 版本中，这些权限位于 PHONE 权限组。

* 如果应用需要访问通话记录或者需要处理去电，则您必须向 CALL_LOG 权限组明确请求这些权限。 否则会发生SecurityException


### 6. 限制访问电话号码

* 在未首先获得 READ_CALL_LOG 权限的情况下，除了应用的用例需要的其他权限之外，运行于 Android 9.0 上的应用无法读取电话号码或手机状态。

* 与来电和去电关联的电话号码可在手机状态广播（比如来电和去电的手机状态广播）中看到，并可通过 PhoneStateListener 类访问。 但是，如果没有 READ_CALL_LOG 权限，则 PHONE_STATE_CHANGED 广播和 PhoneStateListener“提供的电话号码字段为空”。


### 7. target 28 , gradle 4.6

参考链接：

https://blog.csdn.net/jjzhoujun2010/article/details/89647738


### 8. 以 API 级别 28+ 为目标的应用

参考链接：

http://docs.itop.qq.com/reference2/Help/targetapi28.html

https://developer.android.com/about/versions/pie/android-9.0-changes-28


### 9. java.lang.NoClassDefFoundError: Failed resolution of: Lorg/apache/http/ProtocolVersion; Caused by: java.lang.ClassNotFoundException: Didn't find class "org.apache.http.ProtocolVersion"

问题原因

https://issuetracker.google.com/issues/79478779

解决方案：

在AndroidManifest.xml文件中<Application>标签里面加入

````java
<uses-library android:name="org.apache.http.legacy" android:required="false"/>
````

### 10. java.io.IOException: Cleartext HTTP traffic to xxx not permitted

问题原因：

从Android 6.0开始引入了对Https的推荐支持，与以往不同，Android P的系统上面默认所有Http的请求都被阻止了。

````java
<application android:usesCleartextTraffic=["true" | "false"]>
````

原本这个属性的默认值从true改变为false

解决方案:

解决的办法简单来说可以通过在AnroidManifest.xml中的application显示设置

````java
<application android:usesCleartextTraffic="true">
````

更为根本的解决办法是修改应用程序中Http的请求为Https，当然这也需要服务端的支持。


### 11.  java.lang.SecurityException: Failed to find provider ** for user 0; expected to find a valid ContentProvider for this authority

问题原因：

target到android8.0之后对ContentResolver.notifyChange() 以及 registerContentObserver(Uri, boolean, ContentObserver)做了限制

官方解释在这里 ： https://developer.android.com/about/versions/oreo/android-8.0-changes#ccn

解决方案：

简单来说解决的办法就是创建一个contentprovider，并在AndroidManifest里面注册的provider的authority声明为registerContentObserver中uri的authority就可以了。

参考：https://medium.com/@egemenhamutcu/fixing-securityexception-requiring-a-valid-contentprovider-on-android-8-1110d840522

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

### 12. java.lang.RuntimeException: Unable to start activity ComponentInfo{xxxActivity}: java.lang.IllegalStateException: Only fullscreen opaque activities can request orientation

问题原因：

targetsdk26以上，对于透明主题的activity不能够通过manifest设定android:screenOrientation。

具体分析见这里 ： https://zhuanlan.zhihu.com/p/32190223

解决方案：

检查报错的Activity是否在AndroidManifest中声明了android:screenOrientation，若有需要将其去除。


### 13. 适配 checklist

参考链接：  https://www.jianshu.com/p/89ae79af3999
 