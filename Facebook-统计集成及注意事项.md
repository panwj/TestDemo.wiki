# 集成方法
## 前端
### 1
在您的项目中，打开 <your_app> | Gradle Scripts | build.gradle (Project) 并添加以下代码到buildscript { repositories {}} 部分，以便从 Maven 中央存储库下载 SDK：
````java
mavenCentral()
````
### 2
在您的项目中，打开 <your_app> | Gradle Scripts | build.gradle (Module: app) 并添加以下代码到 部分，以便编译最新版本的 SDK： dependencies{}
````java
implementation 'com.facebook.android:facebook-android-sdk:[4,5)'
````
### 3
将 meta-data 元素添加到 application 元素内：
````java
<application android:label="@string/app_name" ...>
    ...
    <meta-data android:name="com.facebook.sdk.ApplicationId" android:value="@string/facebook_app_id"/>
    ...
</application>
````

## facebook平台配置
### 1, 添加 Facebook 应用编号
### 2, 提供您的 Android 项目信息
### 3, 添加开发和发布密钥散列
### Mac 操作系统
要生成开发密钥散列，请打开一个终端窗口，运行以下命令：
````java
keytool -exportcert -alias androiddebugkey -keystore ~/.android/debug.keystore | openssl sha1 -binary | openssl base64
````
### Windows 操作系统
您需要以下各项：
Java 开发包中的密钥和证书管理工具 (keytool)
Google Code Archive 的 Windows 版 openssl-for-windows openssl 函数库
要生成开发密钥散列，请在 Java SDK 文件夹的命令提示符中运行以下命令：
````java
keytool -exportcert -alias androiddebugkey -keystore "C:\Users\USERNAME\.android\debug.keystore" | "PATH_TO_OPENSSL_LIBRARY\bin\openssl" sha1 -binary | "PATH_TO_OPENSSL_LIBRARY\bin\openssl" base64
````

### 生成发布密钥散列
Android 应用必须先使用发布密钥进行电子签名，然后才能上传到商店中。要生成发布密钥散列，请在 Mac 或 Windows 内运行以下命令，并替换您的发布密钥别名和 keystore 路径：
````java
keytool -exportcert -alias YOUR_RELEASE_KEY_ALIAS -keystore YOUR_RELEASE_KEY_PATH | openssl sha1 -binary | openssl base64
````
### 4, 应用添加测试打点，facebook平台检查应用事件

### 注意事项
1, 一个应用最多可以创建 1,000 个不同的事件名称。 如果超出此限制，记录时将显示 100 Invalid parameter错误。

2, 事件名称和参数名称必须使用 2 到 40 个字符，且必须包含字母数字字符、_、- 或空格。每个参数值的长度不能超出 100 个字符。