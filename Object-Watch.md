### Object Watch 
Lens 支持查看 Java 对象的属性的值，引用。

![](https://github.com/iqiyi/Lens/blob/master/art/img_8_obj.png)

#### 添加监控方式

+ 通过代码方式利用 LensUtil 添加：
```Java
LensUtil.watchObject(objectRef);
LensUtil.watchObject("ObjectName", objectRef);
LensUtil.watchField("FieldName", objectRef);
```

+ 通过对象属性列表添加
在对象属性列表中点击属性右侧➕按钮，对象就会被添加到属性监控列表中。

#### 对象属性列表入口
+ 界面分析功能中Activity 信息页面，“查看Activity对象引用信息”按钮
+ 界面分析功能中选控件进入当前组件页面，点击页面最下方按钮

<img src="pics/img_ui_widget_info.png" width="300" />



