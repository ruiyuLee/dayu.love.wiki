# 关于Android LruCache使用总结


在Android应用开发中，免不了有加载大量图片的需求，通常我们会选择使用Volley框架，使用NetworkImageView配合LruCache做图片加载。
如下：
    `imageView.setImageUrl(url, mImageLoader);`


但是这其中会涉及到图片缓存的处理，处理不当也会带来问题。

以下是根据开发过程中抛出的一个个问题，逐步深入研究。
***

LruCache提供了设置缓存图片量大小的接口，但究竟缓存多少图片？是10张，还是5MB？这是个需要考虑的问题。

* 如果缓存的太多，占用内存太大，无疑会增大应用使用过程中对内存的开销，内存使用过高会拖卡应用，甚至带来ANR和OOM问题；
* 如果缓存的图片太少，会降低缓存的作用，增加CPU的负荷。
比如设置缓存10张图片，手机一屏可显示ListView呈现的8张图片，这时快速上下来回滑动ListView时，由于ListView加载了第二屏、第三屏等更多的图片，LruCache这时会把先前缓存的第一屏图片回收，缓存最新一屏的图片，保证图片缓存量不超过10张，如果这时再快速滑动回第一屏，第一屏的图片又要重新加载到内存并缓存到LruCahce，而且LruCache要移除掉第二、第三屏缓存的图片。
这种情况在配置较低的手机上，容易出现ListView加载图片卡闪，而且加大CPU的负载，造成手机耗电发热，甚至造成UI线程阻塞发生ANR崩溃。

所以选择一个适当的图片缓存量，可以很好的避免这些问题。

   _备注：LruCache设置缓存的方式如下：`LruCache(int maxSize)`，  
   maxSize就是设置的缓存量，指缓存项的最大数目，  
   对于其它类型的缓存，表示缓存数据大小的最大总和。(具体什么意思，见下面逐步分析)_

### LruCache的具体用法
缓存50张图片：
```
   int maxSize = 50; // 表示缓存50张图片
   LruCache bitmapCache = new LruCache(maxSize)
```
LruCache每缓存一张图片，都会检查当前缓存的图片数是否<=50，当缓存第51张图片时，LruCache会移除先前缓存的第1张图片，缓存第52张图片时，移除先前缓存的第2张，以此类推，总是要保证最大缓存数为50。

如果图片比较大，平均一张600KB+时，这时应用在使用过程中，内存开销会一直递增，直到缓存满50张时，内存使用量会因为缓存图片而增加30+MB，造成拖卡应用、ANR、OOM等问题。

要解决这个问题，就需要换一种控制缓存量的方式。
不采用缓存图片数量，而是改用控制缓存大小。
有没有一种方案，可以做到当加载小图片时，缓存的数量多一些，当加载较大图片时，缓存的数量少一些，这样动态的基于缓存数据的大小来控制缓存图片的数量？

这就需要覆写sizeof()方法，

```
   int maxSize = 4 * 1024 * 1024; // 4MiB
   LruCache bitmapCache = new LruCache(maxSize) {
       protected int sizeOf(String key, Bitmap value) {
                if (Build.VERSION.SDK_INT < Build.VERSION_CODES.HONEYCOMB_MR1) {
                    return value.getRowBytes() * value.getHeight();
                } else {
                    return value.getByteCount();
                }
   }}
```
这时，maxSize就不在表示缓存图片的张数了，而是表示缓存数据总大小。

这种情况下，LruCache每增加或者移除一张图片时，都会根据sizeOf()标记当前缓存数据的总大小，并控制在<=maxSize的范围内。
这样应用即使在内存配置较低的手机上运行，图片缓存所用到的内存开销不会一直递增，总会控制在maxSize范围。


为什么是`int maxSize = 4 * 1024 * 1024; // 4MiB`由什么决定是4MB，为什么不是8MB、32MB等？
不同手机有不同的内存配置，有低至800MB的，有高达2GB的，不同的硬件配置，系统分配应用的最大内存也不同，
例如在配置1G内存的手机上，一个应用分配的最大可用内存达128MB，而在配置2GB的Nexus 5手机上，一个应用分配的最大可用内存为198MB，在这种应用可用内存分配相差较大的手机上，把LruCache的缓存设置成同样的12MB，可能并不合适，使得应用在2GB内存的手机上，并没有充分利用到大内存的好处。

有没有一种方案可以根据手机硬件配置，动态地设置LruCache的缓存大小？

答案是肯定的。
代码如下：
```
   int maxMemory = (int) Runtime.getRuntime().maxMemory();
   int maxCacheSize = maxMemory / 8;
   LruCache bitmapCache = new LruCache(maxCacheSize) {
       protected int sizeOf(String key, Bitmap value) {
                if (Build.VERSION.SDK_INT < Build.VERSION_CODES.HONEYCOMB_MR1) {
                    return value.getRowBytes() * value.getHeight();
                } else {
                    return value.getByteCount();
                }
   }}
```

这样就可以根据手机的硬件配置，适当设置LruCache的缓存大小，带来应用的流畅体验，同时减少CPU的负载。







