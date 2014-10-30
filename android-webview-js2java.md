Welcome to the ruiyulee.github.io wiki!

#Android WebView和Javascript交互

1.Java调用Javascript；
2.Javascript调用Java；



-------------

1.Java调用Javascript。（Binding JavaScript code to Android code）
```
webView.loadUrl("javascript:js代码");
```

2.Javascript调用Java；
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
