

前言：经常使用ListVew或者GridView的同学肯定非常熟悉setOnItemClickListener方法，这个方法在一般情况下可以非常方便的给ListView/GridView添加子View的点击事件，但是android后期发布的v7包中的RecyclerView却没有setOnItemClickListener方法。
这时，如果想给RecyclerView添加子View点击事件，则没那么容易了。

原因：RecyclerView不支持setOnItemClickListener方法，是因为RecyclerView继承自
    android.view.ViewGroup
而ListView继承自
    android.widget.AbsListView










原文：http://stackoverflow.com/questions/24885223/why-doesnt-recyclerview-have-onitemclicklistener-and-how-recyclerview-is-dif