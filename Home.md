Welcome to the XRecyclerView wiki!
大神   我遇到一个问题  我使用XrecyclerView做列表控件  展示一个倒计时的列表  倒计时的控件用的是https://github.com/iwgang/CountdownView   Adapter使用的是https://github.com/hongyangAndroid/baseAdapter   遇到有时候item时间停止   我想到用onViewAttachedToWindow方法处理这个问题  在这个方法中重新开启倒计时控件    正常的RecyclerView和自己写的adapter是没问题的
但是把XrecyclerView和baseAdapter结合在一起使用时 Adapter里面重写onViewAttachedToWindow这个方法 会报错java.lang.ClassCastException: com.jcodecraeer.xrecyclerview.XRecyclerView$WrapAdapter$SimpleViewHolder cannot be cast to com.zhy.adapter.recyclerview.base.ViewHolder
有什么解决办法吗   或者出一个针对XRecyvlerView的Adapter方便使用   还望解答