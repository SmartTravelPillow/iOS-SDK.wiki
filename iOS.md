# iOS SDK 集成说明

需要 Xcode 11，SDK 支持 iOS 11+。

## 手动安装

[iOS SDK下载](./assets/SDK/iOS/SmartTravelPillow.zip)

下载好的 SDK 是 framework 包，将它添加进项目中
![](./assets/images/iOS/screenshot01.png)
注意 Embed 选项必须是 Embed & Sign。FRAMEWORK_SEARCH_PATHS 路径也需要设置一下。
![](./assets/images/iOS/screenshot02.png)
在 Build Phases 里需要添加一个 Run Script 的步骤（如果有 Embed Frameworks 这步请放在 Embed Frameworks 之后），需要 [Carthage](https://github.com/carthage/carthage)，像下面这样：
![](./assets/images/iOS/screenshot03.png)
如果通过 CocoaPods 安装无需手动设置，这是因为 framework 包含模拟器架构，而通过 Xcode 11 Archives 发布时如果不去除模拟器架构会报错。

SDK 依赖 AFNetworking，但并没有打进 SDK 中，你需要把这几个库以动态库形式添加进来，推荐的方式有两种：

1. 使用 Carthage 以动态库的形式添加；
2. 使用 CocoaPods 带 use_frameworks! 导入。

Carthage 挺简单的，还可以免去日后花时间重新编译，但如果用 CocoaPods 有其它 pod 依赖于这些库，那他们必须都通过 CocoaPods 引入。


SDK 需要额外三方库的版本是：

```
AFNetworing ~> 3.0
```

## 集成

### 项目配置

在 Info.plist 中需设置 `NSCameraUsageDescription` 、`NSBluetoothAlwaysUsageDescription` 字段。连接颈枕设备前需要调用摄像头扫码，要向用户申请摄像头权限；与颈枕设备通讯需要蓝牙权限。

应用能力里，需要开启蓝牙的后台使用权限，如下图所示：
![](./assets/images/iOS/screenshot04.png)
### 编写集成代码

请在 application delegate 中注册 app id

```
import SmartTravelPillow

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        SmartTravelPillow.setup(appID: "YOUR_APP_ID", luanchOption: launchOptions)
        return true
    }
}
```

在进入 SDK 页面前，需要设置当前用户的标识符

```
SmartTravelPillow.userIdentifier = "..."
```

每次启动都需设置，置空相当于解绑用户。SDK 通过这个标识符存取用户的健康报告。

因为没有更多的安全验证，其选取需要特别注意。推荐在 app 后台用户创建时生成一个足够长的 UUID 作为用户标识符，app 接口获取用户信息后再将该 UUID 作为用户标识符传给 SDK。标识符按 UTF-8 字符串算，长度不能超过 128 字节。


> 常见错误的用户标识符方案

使用设备 ID，如广告标识符、identifierForVendor 或其它 UDID 方案。用户的个人数据不应和设备绑定在一起，容易导致用户个人数据无法访问或更换设备被他人访问。
使用后台自增 ID。方便遍历攻击，数据安全接近裸奔。使用这种方案攻击者不需要花多高成本就能随时拖库。
使用用户手机号。第一不安全，针对性读取或被遍历攻击；第二是用户换手机号时数据迁移不好做。


进入 SDK 页面调用 `presentSDKScenes` 方法即可，示例处理：

```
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

```
var error: NSError?
if SmartTravelPillow.canPresentSDKScenesError(&error) {
    // 可以正常进入
}
else {
    // 不能正常进入
    debugPrint(error?.localizedDescription ?? "")
}
```

### 外观配置

SDK 页面中部分控件的外观会跟随 window 的 `tintColor`。推荐在 `application:didFinishLaunchingWithOptions:` 中设置全局颜色。


> 使用半透明主题色

tintColor 可以设置成半透明颜色，但要注意透明度不应过高，半透明背景上的文字可能会难以看清。
同时部分文字会忽略 alpha 值以保证可读性。报告的样式也忽略 alpha。


如果 `tintColor` 比较浅，请将 `SmartTravelPillow.isContolUsingDarkText` 设置为 `true`。

除此之外，`navigationBarBackgroundColor`、`navigationBarItemColor` 和 `statusBarStyle` 属性可用于修改导航栏和状态栏样式，在进入 SDK 页面前设置即可。

### 推送

在报告提交到 SDK 后台并生成完毕后，SDK 后台会给 app 的后台推送报告完成的消息。App 后台可根据需要调用 app 集成的推送服务告知用户报告可以查看。

当用户点击推送需要跳转到具体报告时，在 presentSDKScenes 方法的 options 参数中把报告 ID 传入即可：

```
SmartTravelPillow.presentSDKScenes(from: ..., options: [.reportIDKey : "REPORT_STRING_ID"], complation: ...)
```

## 其它

SDK 支持断网工作，测量、查看本地已缓存的报告都可以在无网环境下进行，但报告的生成需要在有网情况下进行通讯。

如果 SDK 的 app id 过期，测量、报告查看均将暂不可用。

