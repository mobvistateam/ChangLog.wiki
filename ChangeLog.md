# Android SDK 7.X系列
### 7.0.0
      1.优化sdk整体框架

###7.0.1
     1. native广告增加preload接口
     2. 广告展示去重机制优化
###7.1.0
     1.SDK增加应用墙广告样式
     2.广告点击优化

###7.2.0
    1.增加聚合admob
    2.广告抄底请求逻辑调整优化
    3.删除applist上报逻辑
    4.墙加载逻辑优化
    5.Facebook SDK加载保护

###7.2.1
    1.墙内UI展示优化
    2.墙内UI增加自定义接口
    3.修复一些文案上的错误


###7.2.2
    1.Facebook广告adChoices图标展示调整优化
    2.修复墙内GameTab偶尔不能加载广告数据的问题

###7.2.4
    1.优化了主线程耗时，修改了初始化代码

###7.3.0
    1.SDK SIZE
    2.native广告预点击触发条件
    3.预点击和点击控制 2d (done) 动态加载
    4.点击优化
    5.点击上报
    6.多模板
    7.聚合mytarget
    8.新增广告展示集合在进程生命周期内
    9.预加载广告有效期
    10.impression去重
    11.setting带device
    12.广告请求到展现的时间，以及出的是什么广告
    13.参数隐藏preclick
    14.appsetting 插件请求接口
    15.appsetting 预加载数据有效期
    16.墙setting接口在feed中增加轮播帧数
    17.appsetting referer透传开关
    18.appwall style setting更新周期和appsetting
    19.impression队列需要需要去重
    20.native预点击控制触发时机服务端控制
    21.墙内impression上报增加requestid
    22.墙使用onlyimpression上报
    23.native请求广告excludeid增加安装过的列表
    24.native和墙广告请求超时时间控制
    25.unitSetting 超时时间

###7.3.6
    1.新加LBE的需求，用户处理点击结果
    2.新加多模板demo
###7.3.7
    1.替换所有的mac.imei,android_id,其中click_url中的android_id可能会是MD5的加密的大写，其他加密均为base64
    2.增加APPwall的loading自定义功能
    3.修复appwall的轮播帧数
###7.3.8
    1.修改ua的初始化，修复由于UserAgent初始化造成的SDK初始化错误