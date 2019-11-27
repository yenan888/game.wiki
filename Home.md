# 2020 省赛[^1]

## 目录

[TOC]



## 软件系统变化（[2020年省赛说明会pdf](E:\比赛\移动互联\赛项规程与通知\2020黑龙江省赛说明会.pdf)）

1. 开始使用android9.0系统，需要注意9.0的在开发中的变化

   * [5.0-9.0版本变更](https://www.jianshu.com/p/10bdbf883c46?utm_source=desktop&utm_medium=timeline)，涉及到：[动态申请权限（6.0）](https://blog.csdn.net/qq_17766199/article/details/52013501)、通知变化（8.0）
   * [Android9.0 http网络请求解决方案](https://blog.csdn.net/hewenlee/article/details/84097493?tdsourcetag=s_pctim_aiomsg)
   * [android9.0 适配相关](https://juejin.im/post/5d48bfece51d4561f17a5055)
   * [各种版本适配](https://www.jianshu.com/p/a8fd3d1fa0a3)

2. 开始使用智慧制造沙盘

   



## 技术点

### 1. WebView的使用
   * h5与app混合开发成为趋势
   * js代码与java代码互调
   * 参考文章（基础）
        * https://www.jianshu.com/p/345f4d8a5cfa（有两篇，可以都看看比较基础，有GitHub下载）
        * https://www.jianshu.com/p/b9164500d3fb（有两篇）
   * 参考文章（进阶）
        * [Android 混合开发之JsBridge(有GitHub下载)](https://www.jianshu.com/p/c6346796722f)
        * [如何设计一个优雅健壮的Android WebView？](https://blog.klmobile.app/2018/02/27/design-an-elegant-and-powerful-android-webview-part-two/)
        * [随手记Android JS与Native交互实践](https://mp.weixin.qq.com/s?__biz=MzUyNzMwMTAwNw==&mid=2247483719&idx=1&sn=0bd0a69bbd7189bf41cd62c9a4826c01&chksm=fa00e1a7cd7768b1646b181bffa2b55edb2bbf38cc4596af12121ee857a758380c270db09cf4&scene=38#wechat_redirect)
        * [必知必会 | WebView 的一切都在这儿](https://mp.weixin.qq.com/s/Rn7s31nxxY3vWnFRyjyjiA?)
        * [JsBridge实现JavaScript和Java的互相调用](https://mp.weixin.qq.com/s?__biz=MzI1NjEwMTM4OA==&mid=2651231789&idx=1&sn=f11650ad0e18ddc12ece6e7559d5084c&scene=1&srcid=0513BWa7HuHjzPAeManB3w6C#rd)


### 2. 数据库
- GreenDao
- litepal

### 3. 图表
- 定时刷新

### 4. Fragment

* 切换-viewpager
* tablayout
* 参考文章：
    - [Android Fragment 使用解析](https://juejin.im/post/5cadbe046fb9a068ad1b0578)
    - [Fragment，看这篇就够了](https://xiazdong.github.io/2017/06/15/android-fragment/)
### 5. 主要界面控件（改错）
- 侧滑菜单
- toolbar
- 底部按钮
- textview、editview等可能在改错中涉及到的特殊效果。

### 6. 第三方包
- evenbus
- MPAndroidChart
- 插件
    - Gsonformat，json数据转实体类
    - layoutCreator、findViewByMe、android-codegenerator,可以根据布局文件生成Activity,Adapter,Fragement代码，大大节省时间
    - 
### 7.工具类抽取
- 图表
- 数据库
- 网络

### 8.文档编写



    
    







[^1]: 编辑日期2019年11月27日
