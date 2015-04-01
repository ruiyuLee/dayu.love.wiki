# 怎么给RecyclerView添加ItemClickListener？

## 前言：
经常使用ListVew或者GridView的同学肯定非常熟悉setOnItemClickListener方法，这个方法在一般情况下可以非常方便的给ListView/GridView添加子View的点击事件，但是android后期发布的v7包中的RecyclerView却没有setOnItemClickListener方法。
这时，如果想给RecyclerView添加子View点击事件，则没那么容易了。

## 原因：
RecyclerView不支持setOnItemClickListener方法，是因为RecyclerView继承自

    android.view.ViewGroup

而ListView继承自

    android.widget.AbsListView

## 解决方法：
1. 
在RecyclerView.ViewHolder中定义一个接口，并通过构造方法注入外部实现，然后在你希望处理点击事件的View上setOnClickListener，并通过OnClick方法间接回调你自己定义的那个接口。
如下：
````
public static class ViewHolder extends RecyclerView.ViewHolder implements OnClickListener {

public static interface ViewHolderClicks {
    public void onPotato(View caller);
    public void onTomato(ImageView callerImage);
}

public TextView txtViewTitle;
public ImageView imgViewIcon;
public ViewHolderClicks mListener;

public ViewHolder(View itemLayoutView, ViewHolderClicks listener) {
    super(itemLayoutView);
    mListener = listener;
    txtViewTitle = (TextView) itemLayoutView.findViewById(R.id.item_title);
    imgViewIcon = (ImageView) itemLayoutView.findViewById(R.id.item_icon);
    imgViewIcon.setOnClickListener(this);
    itemLayoutView.setOnClickListener(this);
}

@Override
public void onClick(View v) {
    if (v instanceof Imageview){
       mListener.onTomato((ImageView)v)
    } else {
       mListener.onPotato(v);
    }
}

}
````
2.
在RecyclerView.Adapter中实现你在ViewHolder中定义的ViewHolderClicks接口，并注入到ViewHolder。
如下：
````
public class MyAdapter extends RecyclerView.Adapter<MyAdapter.ViewHolder> implements MyAdapter.ViewHolder.ViewHolderClicks{

   String[] mDataset = { "Data" };

   @Override
   public MyAdapter.ViewHolder onCreateViewHolder(ViewGroup parent,
                                                  int viewType) {
       View v = LayoutInflater.from(parent.getContext())
                    .inflate(R.layout.my_layout, parent, false);

       MyAdapter.ViewHolder vh = new ViewHolder(v, this);
        return vh;
    }

    @Override
    public void onPotato(View caller) { 
        Log.d("Poh-tah-tos"); 
    }
    @Override
    public void onTomato(ImageView callerImage) {
        Log.d("To-m8-tohs");
    }

    // Replace the contents of a view (invoked by the layout manager) 
    @Override 
    public void onBindViewHolder(ViewHolder holder, int position) {
        // Get element from your dataset at this position 
        // Replace the contents of the view with that element 
        // Clear the ones that won't be used
        holder.txtViewTitle.setText(mDataset[position]);

    } 

    // Return the size of your dataset (invoked by the layout manager) 
    @Override 
    public int getItemCount() { 
        return mDataset.length;
    } 

  ...
````
这样不但很好地解决了RecyclerView的每一项点击事件，而且可以更自由的给任何一个期望处理Click事件的子View。






原文：http://stackoverflow.com/questions/24885223/why-doesnt-recyclerview-have-onitemclicklistener-and-how-recyclerview-is-dif