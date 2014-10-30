#Android WebView和Javascript交互
更多详细见：http://developer.android.com/intl/zh-cn/guide/webapps/webview.html

* 1.Java调用Javascript；
* 2.Javascript中运行Java代码；

1.Java调用Javascript。（Binding JavaScript code to Android code）
```
webView.loadUrl("javascript:js代码");
```
例如：
```
webView.loadUrl("javascript:alert(\"来自JS的对话框\");");
```

2.Javascript中运行Java代码；
```
public class WebAppInterface {
    Context mContext;

    /** Instantiate the interface and set the context */
    WebAppInterface(Context c) {
        mContext = c;
    }

    /** Show a toast from the web page */
    @JavascriptInterface
    public void showToast(String toast) {
        Toast.makeText(mContext, toast, Toast.LENGTH_SHORT).show();
    }
}
```

You can bind this class to the JavaScript that runs in your WebView with addJavascriptInterface() and name the interface Android. For example:
```
WebView webView = (WebView) findViewById(R.id.webview);
webView.addJavascriptInterface(new WebAppInterface(this), "Android");
```

This creates an interface called Android for JavaScript running in the WebView. At this point, your web application has access to the WebAppInterface class. For example, here's some HTML and JavaScript that creates a toast message using the new interface when the user clicks a button:
```
<input type="button" value="Say hello" onClick="showAndroidToast('Hello Android!')" />

<script type="text/javascript">
    function showAndroidToast(toast) {
        Android.showToast(toast);
    }
</script>
```