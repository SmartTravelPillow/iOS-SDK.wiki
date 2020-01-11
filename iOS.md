# iOS SDK 集成说明

需要 Xcode 11，SDK 支持 iOS 11+。

## 安装

### 使用 CocoaPods

推荐使用 CocoaPods 安装，在 Podfile 添加如下内容，然后执行 `pod install`

```ruby
use_frameworks!

pod 'SmartTravelPillow', :git => 'https://github.com/SmartTravelPillow/iOS-SDK.git'
```

`use_frameworks!` 是必须的，如果你不想开启这个选项，可用 Carthage 或手动导入。

### 使用 Carthage

Cartfile 添加如下内容

```text
binary "https://raw.githubusercontent.com/SmartTravelPillow/iOS-SDK/master/carthage_binary.json"
```

需要额外以 dynamic framework 的形式导入 AFNetworing 3。

```text
github "AFNetworking/AFNetworking" ~> 3.0
```

## 集成

### 权限配置

在 Info.plist 中需设置 `NSCameraUsageDescription` 、`NSBluetoothAlwaysUsageDescription` 字段。连接颈枕设备前需要调用摄像头扫码，要向用户申请摄像头权限；与颈枕设备通讯需要蓝牙权限。

应用能力里，需要开启蓝牙的后台使用权限，如下图所示：
![Uses Bluetoolth LE accessories](./assets/images/iOS/screenshot04.png)

### AppID 注册及初始化

请在 application delegate 中注册 app id

```swift
import SmartTravelPillow

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        SmartTravelPillow.setup(appID: "YOUR_APP_ID", luanchOption: launchOptions)
        return true
    }
}
```

### <a name="user-id"></a>用户标识符设置

在进入 SDK 页面前，需要设置当前用户的标识符

```swift
SmartTravelPillow.userIdentifier = "..."
```

每次启动都需设置，置空相当于解绑用户。SDK 通过这个标识符存取用户的健康报告。

因为没有更多的安全验证，其选取需要特别注意。推荐在 app 后台用户创建时生成一个足够长的 UUID 作为用户标识符，app 接口获取用户信息后再将该 UUID 作为用户标识符传给 SDK。标识符按 UTF-8 字符串算，长度不能超过 128 字节。

> 常见错误的用户标识符方案
>
> 使用设备 ID，如广告标识符、identifierForVendor 或其它 UDID 方案。用户的个人数据不应和设备绑定在一起，容易导致用户个人数据无法访问或更换设备被他人访问。
>
> 使用后台自增 ID。方便遍历攻击，数据安全接近裸奔。使用这种方案攻击者不需要花多高成本就能随时拖库。
>
> 使用用户手机号。第一不安全，针对性读取或被遍历攻击；第二是用户换手机号时数据迁移不好做。

### 进入 SDK 页面

进入 SDK 页面调用 `presentSDKScenes` 方法即可，示例处理：

```swift
SmartTravelPillow.presentSDKScenes(from: viewController, options: nil) { error in
    guard let e = error as NSError? else {
        // 进入成功
        return
    }
    // 下面进行错误处理
    debugPrint(e.localizedDescription)
    guard let code = HYJumpScenesError(rawValue: e.code) else {
        debugPrint("其它错误")
        return
    }
    switch code {
    case .appIDInvaild, .userIDNotSet:
        assertionFailure("配置错误")
    case .appIDExpired:
        debugPrint("App id 过期")
    case .invaildOption:
        assertionFailure("参数错误")
    @unknown default:
        fatalError()
    }
}
```

在调用 `presentSDKScenes` 前，可以调用 `canPresentSDKScenesError` 方法事先判断：

```swift
var error: NSError?
if SmartTravelPillow.canPresentSDKScenesError(&error) {
    // 可以正常进入
}
else {
    // 不能正常进入
    debugPrint(error?.localizedDescription ?? "")
}
```

<!-- 外观说先不给客户看
### 外观配置

SDK 页面中部分控件的外观会跟随 window 的 `tintColor`。推荐在 `application:didFinishLaunchingWithOptions:` 中设置全局颜色。

> 使用半透明主题色
>
> tintColor 可以设置成半透明颜色，但要注意透明度不应过高，半透明背景上的文字可能会难以看清。
>
> 同时部分文字会忽略 alpha 值以保证可读性。报告的样式也忽略 alpha。

如果 `tintColor` 比较浅，请将 `SmartTravelPillow.isContolUsingDarkText` 设置为 true。

除此之外，`navigationBarBackgroundColor`、`navigationBarItemColor` 和 `statusBarStyle` 属性可用于修改导航栏和状态栏样式，在进入 SDK 页面前设置即可。
-->

### 推送

在报告提交到 SDK 后台并生成完毕后，SDK 后台会给 app 的后台推送报告完成的消息。App 后台可根据需要调用 app 集成的推送服务告知用户报告可以查看。

当用户点击推送需要跳转到具体报告时，在 presentSDKScenes 方法的 options 参数中把报告 ID 传入即可：

```swift
SmartTravelPillow.presentSDKScenes(from: ..., options: [
    .reportIDKey : "REPORT_STRING_ID"
    ], complation: ...)
```

## 其它

SDK 支持断网工作，测量、查看本地已缓存的报告都可以在无网环境下进行，但报告的生成需要在有网情况下进行通讯。

如果 SDK 的 app id 过期，测量、报告查看均将暂不可用。

[更新日志](https://github.com/SmartTravelPillow/iOS-SDK/releases)。

## 常见问题

* 运行时报「AFNetworking not found. You must import it as a dynamic framework」异常

  > 请仔细阅读[安装](#安装)部分。
  >
  > 如果使用 CocoaPods，必须带 `use_frameworks!`；
  >
  > 手动或用 Carthage，必须把 AFNetworking 以动态库引入进来。

* 提示「⚠️ The user identifier length is too short, that is a security risk」

  > userIdentifier 过短会严重影响安全性，请仔细阅读[用户标识符设置](#用户标识符设置)部分。

* Xcode 发包时提示「IPA processing failed」

  > 这个错误常见的原因是 embed 的第三方动态库包含模拟器架构，需要在拷贝 framework 时用脚本去除。
  >
  > 只用 CocoaPods 导入应该不会引发这个问题。
  >
  > 用 Carthage 导入，carthage copy-frameworks 这一步不可忽略，详见 [Carthage 文档](https://github.com/carthage/carthage#if-youre-building-for-ios-tvos-or-watchos)。
  >
  > 如果是纯手工导入，推荐添加 carthage copy-frameworks 处理。
