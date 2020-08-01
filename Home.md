####  Lens 让开发更方便  
#### 1. 更新记录  
* 1.2.3 #
  + new: 视图拾取交互优化，多次点击切换到同位置下一视图。
  + bug fix。
* 1.1.0 版本发布，并提交到jcenter。

#### 2. 功能介绍  
* [浮窗使用](https://github.com/iqiyi/Lens/wiki/floating-panel)
* [功能设置](https://github.com/iqiyi/Lens/wiki/setting-panel)
* [页面分析](https://github.com/iqiyi/Lens/wiki/ui-analyze)
* [任务分析](https://github.com/iqiyi/Lens/wiki/task-info)
* [网络分析](https://github.com/iqiyi/Lens/wiki/net-info)
* [DataExplorer](https://github.com/iqiyi/Lens/wiki/data-explorer)
* [DataDump](https://github.com/iqiyi/Lens/wiki/data-dump)
* [Object Watch](https://github.com/iqiyi/Lens/wiki/Object-Watch)
* [快捷方式](https://github.com/iqiyi/Lens/wiki/quick-entrance)
* [AB 测试](https://github.com/iqiyi/Lens/wiki/ab-test)
#### 3. 如何接入  
1. 为项目添加Lens SDK 依赖
```Groovy
dependencies {
    debugImplementation 'com.iqiyi.lens:lens:1.1.0'
    releaseImplementation 'com.iqiyi.lens:lens-no-op:1.1.0'
}
```
2. 在项目中初始化Lens。 
```Java
// 初始化Lens
Lens.init(getApplication(), DebugLog.isDebug());

// 配置Lens: 在Application.onCreate 之后调用
LensUtil.buildConfig()
                .defaultOpen(false)
//                .enableDeviceInfo(true)
//                .enableKeyLog(KeyLogConfig.builder().addFilter("Main").setMaxLine(1000))
//                .enableFPS(true)
//                .enableLaunchTime(true)
//                .setHookFrameWorkImpl(new HookFramework())
                .enableActivityAnalyzer(true)
                .enableNetworkAnalyze(false)
                .enableCrashInfo(true)
                .addCustomBlockEntrance(customBlockEntrance, new BlockFactory())
                .addCustomJumpEntrance(customJumpEntrance, new JumpAction())
                .initAsPluginMode(Lens.isSDKMode())
                .enableViewInfo(true)
                .show(Lens.wrapContext(mApplication), UIUtils.getScreenWidth(mApplication) / 5 * 3);

```

#### 4. API 文档  
1. [LensUtil.buildConfig](https://github.com/iqiyi/Lens/wiki/LensUtil.buildConfig)








