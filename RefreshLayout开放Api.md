* `refreshComplete(boolean isSuccess)`: 通知刷新完成
* `startRefresh()`: 自动刷新/开启刷新
* `setHeaderView(JRefreshHeader headerView)`: 设置headerView
* `setDurationOffset(long duration)`: 设置动画持续时间
* `setRefreshEnable(boolean enable)`: 设置是否启用下拉刷新功能
* `setKeepHeaderWhenRefresh(boolean keep)`: 刷新时，头部是否停留在刷新高度，false将会回到初始位置
* `setPinContent(boolean pinContent)`: 下拉过程中是否不移动contentView
* `setJRefreshListener(JRefreshListener refreshListener)`: 设置刷新监听
* `setJScrollListener(JScrollListener scrollListener)`: 设置头部下拉监听