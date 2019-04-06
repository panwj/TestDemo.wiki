## Android动态更新应用图标

### 使用场景:
  节日更换桌面图标（push, 定时）

### 涉及技术：
  Activity-alias      PackageManager类启用／禁止

### 举例：
````java

Activity 一：
<activity
    android:name="com.applock.security.app.MainActivity"
    android:enabled="false"
    android:exported="true"
    >
    <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <category android:name="android.intent.category.LAUNCHER"/>
    </intent-filter>
</activity>

default标签：
<activity-alias
    android:name="com.applock.security.app.DefaultAliasActivity"
    android:enabled="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:targetActivity="com.applock.security.app.module.adsplash.AdSplashActivity" >
    <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <category android:name="android.intent.category.LAUNCHER"/>
    </intent-filter>
</activity-alias>
 
标签一：
<activity-alias
    <!-- 当前入口的别名 -->
    android:name="com.applock.security.app.CalculatorAliasActivity"
    <!-- 桌面是否显示应用图标 -->
    android:enabled="false"
    <!-- 桌面显示的图标 -->
    android:icon="@drawable/ic_fake_calculateor"
    <!-- 桌面显示的应用名称 -->
    android:label="@string/fake_icon_calculator"
    <!-- 给哪个activity设置别名 -->
    android:targetActivity="com.applock.security.app.MainActivity" >
    <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <category android:name="android.intent.category.LAUNCHER"/>
    </intent-filter>
</activity-alias>

标签二：
<activity-alias
    android:name="com.applock.security.app.WeatherAliasActivity"
    android:enabled="false"
    android:icon="@drawable/ic_fake_weather"
    android:label="@string/fake_icon_weather"
    android:targetActivity="com.applock.security.app.MainActivity" >
    <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <category android:name="android.intent.category.LAUNCHER"/>
    </intent-filter>
</activity-alias>
````

````java
package com.applock.security.app.module.fake.util;

import android.content.ComponentName;
import android.content.Context;
import android.content.pm.PackageManager;
import android.text.TextUtils;

import com.applock.security.app.utils.SpUtil;

public class FakeUtil {

    public static final String FAKE_APP_LOCKER = "AppLocker";
    public static final String FAKE_CALCULATOR = "Calculator";
    public static final String FAKE_WEATHER = "Weather";
    public static final String FAKE_COMPASS = "Compass";

    //alisa
    private static final String ALIAS_DEFAULT_ICON = "com.applock.security.app.DefaultAliasActivity";
    private static final String ALIAS_FAKE_CALCULATOR = "com.applock.security.app.CalculatorAliasActivity";
    private static final String ALIAS_FAKE_WEATHER = "com.applock.security.app.WeatherAliasActivity";
    private static final String ALIAS_FAKE_COMPASS = "com.applock.security.app.CompassAliasActivity";

    private static final String PREF_FAKE_ICON = "pref_fake_icon";

    private PackageManager mPackageManager;

    public FakeUtil(Context context) {
        mPackageManager = context.getPackageManager();
    }


    public static void setFakeIcon(Context context, String type) {
        SpUtil.getDefaultSp(context)
                .edit()
                .putString(PREF_FAKE_ICON, type)
                .apply();
    }

    public static String getFakeIcon(Context context) {
        return SpUtil.getDefaultSp(context).getString(PREF_FAKE_ICON, FAKE_APP_LOCKER);
    }

    public static boolean isFakeIcon(Context context, String type) {
        if (TextUtils.equals(type, getFakeIcon(context))) return true;
        return false;
    }

    public void changedIcon(Context context) {
        String fakeType = FakeUtil.getFakeIcon(context);
        changeIconState(context, fakeType);
    }

    /**
     * 更换app 图标
     *
     * @param context    context
     * @param changeType changeIcon
     */
    public void changeIconState(Context context, String changeType) {

        ComponentName defaultComponentName = new ComponentName(context, ALIAS_DEFAULT_ICON);
        ComponentName calculatorComponentName = new ComponentName(context, ALIAS_FAKE_CALCULATOR);
        ComponentName weatherComponentName = new ComponentName(context, ALIAS_FAKE_WEATHER);
        ComponentName compassComponentName = new ComponentName(context, ALIAS_FAKE_COMPASS);

        boolean componentState;

        if (FAKE_APP_LOCKER.equals(changeType)) {

            disableComponent(calculatorComponentName);
            disableComponent(weatherComponentName);
            disableComponent(compassComponentName);

            componentState = isComponentState(defaultComponentName);
            if (componentState) {
                enableComponent(defaultComponentName);
            }

        } else if (FAKE_CALCULATOR.equals(changeType)) {
            disableComponent(defaultComponentName);
            disableComponent(weatherComponentName);
            disableComponent(compassComponentName);

            componentState = isComponentState(calculatorComponentName);
            if (componentState) {
                enableComponent(calculatorComponentName);
            }

        } else if (FAKE_WEATHER.equals(changeType)) {
            disableComponent(defaultComponentName);
            disableComponent(calculatorComponentName);
            disableComponent(compassComponentName);

            componentState = isComponentState(weatherComponentName);
            if (componentState) {
                enableComponent(weatherComponentName);
            }
        } else if (FAKE_COMPASS.equals(changeType)) {
            disableComponent(defaultComponentName);
            disableComponent(calculatorComponentName);
            disableComponent(weatherComponentName);

            componentState = isComponentState(compassComponentName);
            if (componentState) {
                enableComponent(compassComponentName);
            }
        }
    }

    /**
     * 启用组件 *
     * @param componentName
     * 重要方法
     */
    private void enableComponent(ComponentName componentName) {
        try {
            int state = mPackageManager.getComponentEnabledSetting(componentName);
            if (PackageManager.COMPONENT_ENABLED_STATE_ENABLED == state) {
                //已经启用
                return;
            }
            //PackageManager.COMPONENT_ENABLED_STATE_ENABLED可用状态
            mPackageManager.setComponentEnabledSetting(componentName,
                    PackageManager.COMPONENT_ENABLED_STATE_ENABLED,
                    /*PackageManager.DONT_KILL_APP*/0);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * 禁用组件 *
     * @param componentName
     * 重要方法
     */
    private void disableComponent(ComponentName componentName) {
        try {
            int state = mPackageManager.getComponentEnabledSetting(componentName);
            if (PackageManager.COMPONENT_ENABLED_STATE_DISABLED == state) {
                //已经禁用
                return;
            }
            //PackageManager.COMPONENT_ENABLED_STATE_DISABLED不可用状态
            mPackageManager.setComponentEnabledSetting(componentName,
                    PackageManager.COMPONENT_ENABLED_STATE_DISABLED,
                    PackageManager.DONT_KILL_APP);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * 当前组件的状态,判断当前enable状态
     * 即使xml里面设置enable=false 标志位第一次获取时 还是COMPONENT_ENABLED_STATE_DEFAULT
     * 所以这里判断是否为enable
     *
     * @param componentName return true 未被应用为可显示
     */
    private boolean isComponentState(ComponentName componentName) {
        //默认图标且为默认状态则返回false
        return !(ALIAS_DEFAULT_ICON.equals(componentName.getClassName()) && mPackageManager.getComponentEnabledSetting(componentName) == PackageManager.COMPONENT_ENABLED_STATE_DEFAULT)
                && mPackageManager.getComponentEnabledSetting(componentName) != PackageManager.COMPONENT_ENABLED_STATE_ENABLED;
    }


    private String getAliasName(String fakeType) {
        switch (fakeType) {
            case FAKE_APP_LOCKER:
                return ALIAS_DEFAULT_ICON;
            case FAKE_CALCULATOR:
                return ALIAS_FAKE_CALCULATOR;
            case FAKE_COMPASS:
                return ALIAS_FAKE_COMPASS;
            case FAKE_WEATHER:
                return ALIAS_FAKE_WEATHER;
                default: return ALIAS_DEFAULT_ICON;
        }
    }
}
````

### 遇到的坑
1. 更换图标后app会关闭
解决方式：在退出应用的时候在执行更换图标的方法，包括back键，home键。

2. 生成图标慢
在更改状态时我们传入的flag可以是PackageManager.DONT_KILL_APP或者是0，0表示会杀死包含该组件的app, 图标也会立即更改，但是该方法之后的方法都不会调用了，因为组件被kill。

3. 更换图标后android studio就不能更新app了

4. 更换图标后在部分手机上会有图标位置更改的现象

5. 覆盖安装测试时，编译版本的方式要用命令，否则会覆盖安装失败，提示原因是签名不一致。例如，通过studio run编译安装一个版本后，在用命令编译一个高版本的app，然后通过adb install -r覆盖安装将会提示签名不一致，安装失败。

6. 桌面出现多个图标或图标消失问题
任何app都会更新，进行覆盖安装，但是Manifest的配置不当导致出现难以挽回的问题

````java
方案一：

     1、从上面的xml里配置可见，一个Activity和两个Activity-alisa的配置情况：

            Activity的android:enabled="false"
            第一个Activity-alias的android:enabled="true"
            第二个Activity-alias的android:enabled="false"

            所以App打开，桌面上默认的就是使用第一个Activity-alias的名字和图标。

      2、如果新版本的配置还是按照这个配置（即使添加了新的alias，只要默认的Activity-alias不发生变化）客户端额升级覆盖安装，是不会出现错误的。
````

````java
方案二：

 1、如果新版本把Activity的enable设置为true（方案二），则桌面上除了原来的Activity-alias图标之外，还拥有了该Activity的图标，即有了两个图标；

      Activity的android:enabled="true"
      第一个Activity-alias的android:enabled="false"
      第二个Activity-alias的android:enabled="false"

      3、如果试图使用使用上面的代码里的disableComponent方法或者android:enabled="false"隐藏显示的Activity-alias图标，则导致两个图标都消失；
````

    方案二将会出现两个图标，如果在用方案一覆盖安装，将会导致图标消失

7. 更换图标后，再次打开应用切换页面（activity实现的页面跳转），会出现进入页面后该页面自动关闭的情况，这个与调用更换图标的时机相关。
 