这里介绍一个怪异的问题，就是android的webview加载某些js时，如果js中使用了localStorage的属性，js会加载出错：找不到该属性。

     * 这里牵扯WebView比较怪异的一个问题，Android 4.4 以后的 WebView 是基于 chromium 内核的，
     * HTML5的Storage有两种：
     * 1.sessionStorage: 会话 (session) 级别的数据存储，会话结束后，相关的数据就会被清除掉。
     * 2.localStorage: 用于持久化的本地存储，除非主动删除数据，否则数据是永远不会过期的。
     * 作为 HTML5 标准的一部分，绝大多数的浏览器都是支持 localStorage 的，
     * 但是鉴于它的安全特性（任何人都能读取到它，尽管有相应的限制，将敏感数
     * 据存储在这里依然不是明智之举），Android 默认是关闭该功能的。
     * 这样就会引发出一个问题：
     * WebView加载某些js代码时，WebView会找不到js中的localStorage属性，例如localStorage.index ，
     * 这时WebView报错：
     * TypeError: Cannot read property 'index' of null"
     * 所以，WebView要设置webSettings.setDomStorageEnabled(true);

解决办法：
```
webSettings.setDomStorageEnabled(true);
```