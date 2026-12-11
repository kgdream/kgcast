### 之前是叫KTV(因为像唱K的所以换了叫K·Cast)
# K·Cast 交接文档

## 项目
- 名称：K·Cast（投屏软件），桌面端 + 安卓端双端产品。
- 当前阶段：桌面/安卓都可「投放」，桌面/安卓都可「接收」，双向互通。

## 技术栈
| 端 | 技术 | 目标 |
|---|---|---|
| 桌面 | .NET Framework 4.8 + WPF | `net48`，单 exe |
| 安卓 | .NET 10 + MAUI | `net10.0-android`，Release AOT |

## 目录
```
KGTV/
  logo/                     原始 logo 资源
  KTV.Desktop/
    App.xaml                色板 / 字体 / 返回键 / 主按钮 / 数字输入样式
    MainWindow.xaml         仅承载 Frame，启动时强制在主屏居中
    Pages/HomePage.xaml     首页：logo + KTV + 投放/接收
    Pages/CastPage.xaml     投放：选屏幕/输分辨率/帧率/码率/设备数 → 开始 → 显示 6 位密码，停止恢复
    Pages/ReceivePage.xaml  接收：6 格密码 + 可选画质 → 全屏画面
    Services/ScreenCastServer.cs  抓屏 + MJPEG HTTP + UDP 广播（参数化、多设备、接收端限流）
    Services/ScreenCastOptions.cs 桌面投放参数（长边/帧率/码率/设备数/屏幕）
    Services/ScreenInfo.cs        显示器枚举（屏幕1 - Lenovo G34w-10）+ 本机网络名
    Services/CastClient.cs        UDP 发现 + MJPEG 接收
    Assets/                 logo.png / app.ico
    app.manifest            PerMonitorV2 DPI
  KTV.Mobile/
    Pages/HomePage.xaml     投放/接收同一行
    Pages/CastPage.xaml     开始 → 系统录屏授权 → 密码 + 停止
    Pages/ReceivePage.xaml  输密码 → 查找 → 进入播放页
    Pages/ViewerPage.xaml   原生 MJPEG 解码 + ImageView 显示，返回键自动隐藏
    Services/LanDiscovery.cs UDP 按密码发现投放端
    Services/NetworkInfo.cs  本机 Wi-Fi 名称 / 有线网络
    Platforms/Android/ScreenCastService.cs   MediaProjection 采集 + MJPEG 服务
    Platforms/Android/ScreenCastBridge.cs    录屏授权 / 前台服务桥
    Platforms/Android/      Manifest（INTERNET / FGS / MediaProjection）
  build.bat                 编译两端 + 双 ABI APK，汇总到 dist/
  dist/                     KTV.exe、KTV-Android-arm64.apk、KTV-Android-armv7.apk
```

## 构建
```bat
build.bat
```
- 桌面：`KTV.Desktop\bin\Release\net48\KTV.exe` → `dist\KTV.exe`
- 安卓 64 位（armv8）：`-p:RuntimeIdentifier=android-arm64` → `dist\KTV-Android-arm64.apk`
- 安卓 32 位（armv7）：`-p:RuntimeIdentifier=android-arm` → `dist\KTV-Android-armv7.apk`
- 已验证：arm64 包只含 `lib/arm64-v8a`，v7a 包只含 `lib/armeabi-v7a`
- 注意：`android-arm` = 32 位 armv7，`android-arm64` = armv8
