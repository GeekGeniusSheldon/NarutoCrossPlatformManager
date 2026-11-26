# Naruto CrossPlatform Manager（源码工程）

## 当前状态
这是 Android Studio 可打开的 Kotlin 原生 Android 工程源码，不是已经编译签名的 APK。

- 内置仓库当前唯一可核实的 `iOS.xml`
- 支持从手机导入其他平台的 SharedPreferences XML
- KernelSU/Magisk `su` 授权后直接复制到游戏私有目录
- 应用前自动强制停止游戏并备份旧配置
- 支持手动备份与恢复最近备份

## 重要限制
上游仓库当前只包含一份 XML，不能据此生成真实的 Android/其他端配置。请勿把同一份 XML 改名为四个平台配置。需要从各平台对应游戏客户端提取各自的 `com.tencent.KiHan.v2.playerprefs.xml`，再通过 APK 导入。

## 构建
用 Android Studio 打开本目录，等待 Gradle 同步，选择 Build > Build APK(s)。

建议先在测试账号/可恢复环境验证。目标包名固定为 `com.tencent.KiHan`；若游戏包名或版本不同，需要调整 MainActivity.kt 中的 pkg 与相对路径。

## 安全说明
应用会请求 Root，并可写入 `/data/user/0/com.tencent.KiHan/`。只安装自己构建、信任的版本。脚本将目标 XML 权限设为 600，而不是上游脚本的 666。
