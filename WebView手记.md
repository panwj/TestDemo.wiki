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
A WebView has several customization points where you can add your own behavior. These are:

Creating and setting a _**WebChromeClient**_ subclass. This class is called when something that might impact a browser UI happens, for instance, progress updates and JavaScript alerts are sent here (see Debugging Tasks).

Creating and setting a _**WebViewClient**_ subclass. It will be called when things happen that impact the rendering of the content, eg, errors or form submissions. You can also intercept URL loading here (via shouldOverrideUrlLoading()).

Modifying the_** WebSettings**_, such as enabling JavaScript with setJavaScriptEnabled().

Injecting Java objects into the WebView using the _**addJavascriptInterface**_(Object, String) method. This method allows you to inject Java objects into a page's JavaScript context, so that they can be accessed by JavaScript in the page.

### WebView常用方法总结

//与Javascript配合使用
void addJavascriptInterface (Object object, String name)
//webview是否有历史记录
boolean canGoBack ()
//webview是否可以跳转到设置页面在（历史缓存页面）
boolean canGoBackOrForward (int steps)
canGoForward
//webview是否可以放大
boolean canZoomIn ()
//webview是否可以缩小
boolean canZoomOut ()
//清除缓存，true:包含磁盘文件
void clearCache (boolean includeDiskFiles)
//清楚历史记录
void clearHistory ()
void clearMatches ()
//清除SSL证书
clearSslPreferences
//销毁webview
void destroy ()
WebSettings getSettings ()
String getUrl ()
void goBack ()
void goBackOrForward (int steps)
void goForward ()
//String: the MIME type of the data, e.g. 'text/html'
void loadData (String data, String mimeType, String encoding)
void loadUrl (String url)
void savePassword (String host, String username, String password)
void setWebChromeClient (WebChromeClient client)
void setWebViewClient (WebViewClient client)


### 注意部分
1,JavaScript相关：如果加载的网页中包含JavaScrip，我们需要允许使用JavaScript, 例如：

````java
WebView myWebView = (WebView) findViewById(R.id.webview);
WebSettings webSettings = myWebView.getSettings();
webSettings.setJavaScriptEnabled(true);
````

2,JavaScript代码与Android代码相结合使用，例如：
首先需要在android应用中添加接口：
````java
public class WebAppInterface {
    Context mContext;

    /** Instantiate the interface and set the context */
    WebAppInterface(Context c) {
        mContext = c;
    }

    /** Show a toast from the web page  */
    @JavascriptInterface
    public void showToast(String toast) {
        Toast.makeText(mContext, toast, Toast.LENGTH_SHORT).show();
    }
}

WebView webView = (WebView) findViewById(R.id.webview);
webView.addJavascriptInterface(new WebAppInterface(this), "Android");

javascript
<input type="button" value="Say hello" onClick="showAndroidToast('Hello Android!')" />
<script type="text/javascript">
    function showAndroidToast(toast) {
        Android.showToast(toast);
    }
</script>
````
注意：如果应用的 targetSdkVersion 大于等于17,必须要在接口方法添加注释 @JavascriptInterface
If you've set your targetSdkVersion to 17 or higher, you must add the @JavascriptInterface annotation to any method that you want available to your JavaScript (the method must also be public). If you do not provide the annotation, the method is not accessible by your web page when running on Android 4.2 or higher.

There's no need to initialize the Android interface from JavaScript. The WebView automatically makes it available to your web page. So, at the click of the button, the showAndroidToast() function uses the Android interface to call the WebAppInterface.showToast() method.

3,WebView中有跳转链接
  webview中有需要跳转的链接，如果我们不做处理，android应用会自行处理（如果设置默认浏览器，使用默认的打开，否则弹出系统选择框），作处理，会在该webview中打开，自己处理需使用setWebViewClient()， 示例如下：
````java
WebView myWebView = (WebView) findViewById(R.id.webview);
myWebView.setWebViewClient(new WebViewClient());

private class MyWebViewClient extends WebViewClient {
    @Override
    public boolean shouldOverrideUrlLoading(WebView view, String url) {
        /** false: 在webview中处理，  true: android自行处理 */
        if (Uri.parse(url).getHost().equals("www.example.com")) {
            // This is my web site, so do not override; let my WebView load the page
            return false;
        }
        // Otherwise, the link is not for a page on my site, so launch another Activity that handles URLs
        Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse(url));
        startActivity(intent);
        return true;
    }
}
````

4处理导航
````java
When your WebView overrides URL loading, it automatically accumulates a history of visited web pages. You can navigate backward and forward through the history with goBack() and goForward().

For example, here's how your Activity can use the device Back button to navigate backward:

@Override
public boolean onKeyDown(int keyCode, KeyEvent event) {
    // Check if the key event was the Back button and if there's history
    if ((keyCode == KeyEvent.KEYCODE_BACK) && myWebView.canGoBack()) {
        myWebView.goBack();
        return true;
    }
    // If it wasn't the Back key or there's no web page history, bubble up to the default
    // system behavior (probably exit the activity)
    return super.onKeyDown(keyCode, event);
}
The canGoBack() method returns true if there is actually web page history for the user to visit. Likewise, you can use canGoForward() to check whether there is a forward history. If you don't perform this check, then once the user reaches the end of the history, goBack() or goForward() does nothing.
````

5, 浏览网址安全提示(当打开网页不安全时，会先给出浏览网页不安全提醒)
````java
<manifest>
    <meta-data android:name="android.webkit.WebView.EnableSafeBrowsing"
               android:value="true" />
    ...
    <application> ... </application>
</manifest>
````

6,WebView渲染器崩溃：
  当系统内存不足时，可能引起webview 渲染器崩溃，那么这时与该渲染器绑定的webview对象是不能重复使用的。当崩溃时有两种处理情况，可以允许程序继续执行或者不。如果继续执行，那么之前的webview对象必须从视图层次结构中删除实例，并将该实例销毁以继续执行，然后需要创建一个新的webview对象，继续加载网页（但是load相同网页也可能继续崩溃）

Caution: If your app continues executing after the renderer process goes away, the associated instance of WebView cannot be reused, no matter whether the renderer process is killed or crashes. Your app must remove the instance from the view hierarchy and destroy the instance to continue executing. Your app must then create an entirely new instance of WebView to continue rendering web pages.

````java
public class MyRendererTrackingWebViewClient extends WebViewClient {
    private WebView mWebView;

    @Override
    public boolean onRenderProcessGone(WebView view,
            RenderProcessGoneDetail detail) {
        if (!detail.didCrash()) {
            // Renderer was killed because the system ran out of memory.
            // The app can recover gracefully by creating a new WebView instance
            // in the foreground.
            Log.e("MY_APP_TAG", "System killed the WebView rendering process " +
                    "to reclaim memory. Recreating...");

            if (mWebView != null) {
                ViewGroup webViewContainer =
                        (ViewGroup) findViewById(R.id.my_web_view_container);
                webViewContainer.removeView(mWebView);
                mWebView.destroy();
                mWebView = null;
            }

            // By this point, the instance variable "mWebView" is guaranteed
            // to be null, so it's safe to reinitialize it.

            return true; // The app continues executing.应用继续执行
        }

        // Renderer crashed because of an internal error, such as a memory
        // access violation.
        Log.e("MY_APP_TAG", "The WebView rendering process crashed!");

        // In this example, the app itself crashes after detecting that the
        // renderer crashed. If you choose to handle the crash more gracefully
        // and allow your app to continue executing, you should 1) destroy the
        // current WebView instance, 2) specify logic for how the app can
        // continue executing, and 3) return "true" instead.
        return false;
    }
}
````

7,全屏
In order to support full screen — for video or other HTML content — you need to set a WebChromeClient and implement both onShowCustomView(View, WebChromeClient.CustomViewCallback) and onHideCustomView(). If the implementation of either of these two methods is missing then the web contents will not be allowed to enter full screen. Optionally you can implement getVideoLoadingProgressView() to customize the View displayed whilst a video is loading.

8,WebView高度
推荐设置WebView的高度是固定值或者march_parent,当webview的高度是march_parent时，父控件的高度不能是wrap_content,否则视图可能有问题