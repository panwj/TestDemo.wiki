### 有用的链接
学习javascript :  http://blog.csdn.net/faithmy509/article/details/42078233

facebook 相关链接 ： https://developers.facebook.com/docs/javascript/examples

重点看改链接 ： http://www.jianshu.com/p/e3965d3636e7 

### WebView使用方式

1,将WebView作为控件或布局加入应用， 例如：
````java
<?xml version="1.0" encoding="utf-8"?>
<WebView  xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/webview"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
/>

//加载网页
WebView myWebView = (WebView) findViewById(R.id.webview);
myWebView.loadUrl("http://www.example.com");

//添加网络权限
<manifest ... >
    <uses-permission android:name="android.permission.INTERNET" />
    ...
</manifest>

````