# android如何解决点击EditText以外区域隐藏软键盘？

## 前言：
* 先讲一个需求：在Activity中有个输入框(EditText)，在EditText获取Focus弹出软键盘后，点击输入框以外的其他区域，收起软键盘。

如图：常见的点击EditText以外区域收起软键盘

[[images/device-2015-04-02-211416-480x853.png]]

这个问题大多Android开发者应该都会遇到，通常较为简单的解决办法是选择Activity中非EditText的一个较大的View，向该View注册OnTouchListener，然后在onTouch方法中处理隐藏软键盘。
> 或者覆写Activity的`onTouchEvent(MotionEvent event)`，然后在其中处理隐藏键盘。

代码如下：
````
        View parent ...
        
        parent.setOnTouchListener(new View.OnTouchListener() {
            @Override
            public boolean onTouch(View v, MotionEvent event) {
                
                //隐藏软件盘代码
                return false;
            }
        });
````
````
public class MainActivity ...

    @Override
    public boolean onTouchEvent(MotionEvent event) {

        //隐藏软件盘代码
        
        return super.onTouchEvent(event);
    }
...
````
这种解决办法的弊端是，一旦这个注册OnTouchListener的View(实例代码中的parent)是Scrollable的view(如ListView、GridView、ScrollView等)时，由于Scrollable的View优先处理了MotionEvent，所以parent所注册的onTouch和Activity的onTouchEvent并不会执行，所以这种解决方法失效。

## 最终解决办法：
为了避免Activity所派发的事件因被其他View消化掉，而造成你期望的onTouch没有执行，所以还是在Activity的`dispatchTouchEvent(MotionEvent ev)`方法中处理，毕竟这里可以优先处理事件。

代码如下：
```
public class MainActivity ...

    @Override
    public boolean dispatchTouchEvent(MotionEvent ev) {
        boolean block = false;
        View v = getCurrentFocus();
        if (v != null &&
                (ev.getAction() == MotionEvent.ACTION_UP || ev.getAction() == MotionEvent.ACTION_MOVE) &&
                v instanceof EditText &&
                !v.getClass().getName().startsWith("android.webkit.")) {
            int scrcoords[] = new int[2];
            v.getLocationOnScreen(scrcoords);
            float x = ev.getRawX() + v.getLeft() - scrcoords[0];
            float y = ev.getRawY() + v.getTop() - scrcoords[1];

            if (x < v.getLeft() || x > v.getRight() || y < v.getTop() || y > v.getBottom())
                block = AppFunction.hideKeyboard(this);//隐藏软键盘方法
        }
        if (block) {
            getWindow().getDecorView().requestFocus();
            return true;
        }
        return super.dispatchTouchEvent(ev);
    }

...
```


