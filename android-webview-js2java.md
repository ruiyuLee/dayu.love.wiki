#Android WebView和Javascript交互
更多详细见：http://developer.android.com/intl/zh-cn/guide/webapps/webview.html

* 1.Java调用Javascript；（WebView的JS注入）
* 2.Javascript中运行Java代码；（JS中注入Java代码）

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
利用addJavascriptInterface()，并将java的实现命名为'Android',这时上面的代码即可运行在WebView中。
For example:
```
WebView webView = (WebView) findViewById(R.id.webview);
webView.addJavascriptInterface(new WebAppInterface(this), "Android");
```
JavaScript如何运行Java代码？
以下是一段可以调用WebAppInterface类的js例子：
```
<input type="button" value="Say hello" onClick="showAndroidToast('Hello Android!')" />

<script type="text/javascript">
    function showAndroidToast(toast) {
        Android.showToast(toast);
    }
</script>
```

#####WebView注入外链js
```
        String js = "var newscript = document.createElement(\"script\");";
        js += "newscript.src=\"http://www.woolom.com/themes/run.js\";";
        js += "newscript.onload=function(){" +
                "   isPlayerPage();" +
                "};";
        js += "document.body.appendChild(newscript);";
        webView.loadUrl("javascript:" + js);
```

