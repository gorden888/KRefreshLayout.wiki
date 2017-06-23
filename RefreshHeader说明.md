* **method** `getView()` 返回当前View,用于RefreshLayout中获取header View
* **method** `succeedRetention()` 刷新成功后header停留时间,此时间内可做一些动画效果
* **method** `failingRetention()` 刷新失败后header停留时间
* **method** `refreshHeight()` 刷新高度,下拉高度达到这个值释放才会触发刷新
* **method** `maxOffsetHeight()` 最大下拉高度
* **method** `onReset()` 当没开始刷新或者刷新完成的时候,header回到初始位置将触发
* **method** `onPrepare()` 当未开始刷新，用户准备下拉的时候触发
* **method** `onRefresh()` 开始刷新的时候触发
* **method** `onComplete(boolean isSuccess)` 刷新完成后触发,isSuccess对应用户调用refreshComplete(boolean isSuccess)
* **method** `onScroll(int distance,float percent,boolean refreshing)` 
<br/>滚动过程中触发,`distance`:总移动距离.`percent`:移动比例(1.0为刷新高度).`refresh`:是否正在刷新