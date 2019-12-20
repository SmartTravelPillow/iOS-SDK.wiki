# Android SDK 集成说明

## 资源包导入

<a href="./assets/SDK/Android/SmartTravelPillow-1.0.9.aar" target="_blank">Android SDK下载</a>

将下载的 aar文件 复制到 app 模块下的 libs 文件中
打开 app/build.gradle ，在 dependencies 中添加相应的包的引用 :
```
implementation fileTree(dir: 'libs', include: ['*.jar', '*.aar'])
or
implementation files('libs/SmartTravelPillow.aar')
```

![](./assets/images/Android/screenshot01.png)

repositories {
    maven { url 'https://jitpack.io' }
}

需要引入下面依赖
*  implementation 'com.android.support:recyclerview-v7:29.+' 
*  implementation 'com.android.support:cardview-v7:29.+'
  
v1.0.9+ 必须引入下面的依赖
*  implementation 'com.google.code.gson:gson:2.8.5'
*  implementation 'io.reactivex.rxjava2:rxjava:2.0.5'
*  implementation 'io.reactivex.rxjava2:rxandroid:2.0.2'
*  implementation 'com.uber.autodispose:autodispose:0.8.0'
*  implementation 'com.uber.autodispose:autodispose-android:0.8.0'
*  implementation 'com.uber.autodispose:autodispose-android-archcomponents:0.8.0'
*  implementation 'com.squareup.okhttp3:okhttp:3.11.0'
*  implementation 'com.squareup.retrofit2:retrofit:2.4.0'
*  implementation 'com.squareup.retrofit2:adapter-rxjava2:2.4.0'
*  implementation 'com.squareup.retrofit2:converter-gson:2.4.0'
*  implementation 'com.tencent.bugly:crashreport:2.6.6.1'
*  implementation 'com.github.PhilJay:MPAndroidChart:v3.1.0'
*  implementation 'com.dlazaro66.qrcodereaderview:qrcodereaderview:2.0.3'
*  implementation 'com.github.bumptech.glide:glide:4.8.0'
*  annotationProcessor 'com.github.bumptech.glide:compiler:4.8.0'

## SDK 配置

在混淆文件proguard-rules.pro中加入如下配置即可：
```
-dontwarn com.hytech.**-keep class com.hytech.**{*;}
```

## SDK 初始化
     在您应用的启动入口（Application的onCreate中）调用SDK的初始化代码：

```
SmartTravelPillowManage.getInstance()
        .init(context, "appId")
        .bindUser("xxxxxxxx")
        .setLogEnabled(true);
```

*参数含义：*

```
context  设备上下文，必填
appId    平台申请的，必填
setLogEnabled   `参数:`` ``boolean`` ``默认为``false``，如需查看``LOG``设置为``true`
bindUser  用户唯一标识，用户相关的数据通过这个值进行关联，必填
```

错误Log：

```
 如果 AppID 不合法或是过期会打印Log内容为 appID err： xxxx
```

## 全局Log

```
Log的tag = SmartTravelPillow
```


## 权限
   摄像头权限，蓝牙权限，位置权限，闪光灯，文件读写权限

```
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.FLASHLIGHT" />

```

## 启动页Activity

```
import com.hytech.smarttravelpillow.ui.HealthScanningActivity;

startActivity(new Intent(this, HealthScanningActivity.class));
```

## 其它说明

```
如果提示sdk过期，测量和历史测量报告将不可用
在无网状态下，可查看上次缓存的报告，可以进行检测但是报告需要在有网状态下存储到服务器
```


## 依赖冲突

库中用到的第三方库，有可能存在依赖冲突问题，需要排除依赖，通过如下方式

```
implementation ('com.xxxxx:3.0.4'){
    exclude group: 'com.squareup.okhttp3', module: 'okhttp'
}
```

## 用到的开源库如下

```
com.jakewharton:butterknife:8.4.0
com.jakewharton:butterknife-compiler:8.4.0
io.reactivex.rxjava2:rxjava:2.0.5
io.reactivex.rxjava2:rxandroid:2.0.2
com.uber.autodispose:autodispose:0.8.0
com.uber.autodispose:autodispose-android-archcomponents:0.8.0
com.uber.autodispose:autodispose-android:0.8.0
com.google.code.gson:gson:2.8.5
com.squareup.okhttp3:okhttp:3.11.0
com.squareup.retrofit2:retrofit:2.4.0
com.squareup.retrofit2:adapter-rxjava2:2.4.0
com.squareup.retrofit2:converter-gson:2.4.0
com.dlazaro66.qrcodereaderview:qrcodereaderview:2.0.3
com.squareup.leakcanary:leakcanary-android:1.5.4
com.github.bumptech.glide:glide:3.7.0
com.github.PhilJay:MPAndroidChart:v3.1.0
```

## 常见问题
```
1. 报Invoke-customs are only supported starting with Android O (--min-api 26)]
   在app的build.gradle中添加如下代码
    android {
        compileOptions {
            sourceCompatibility JavaVersion.VERSION_1_8
            targetCompatibility JavaVersion.VERSION_1_8
        }
    }
```







