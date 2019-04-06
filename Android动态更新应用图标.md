## Android动态更新应用图标

### 使用场景:
  节日更换桌面图标（push, 定时）

### 涉及技术：
  Activity-alias
  PackageManager类启用／禁止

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
 
标签一：
<activity-alias
    android:name="com.applock.security.app.CalculatorAliasActivity"
    android:enabled="false"
    android:icon="@drawable/ic_fake_calculateor"
    android:label="@string/fake_icon_calculator"
    android:targetActivity="com.applock.security.app.module.adsplash.AdSplashActivity" >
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
    android:targetActivity="com.applock.security.app.module.adsplash.AdSplashActivity" >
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
