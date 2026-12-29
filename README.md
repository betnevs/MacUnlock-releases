# MacUnlock 安装与自动更新通道

> 本仓库仅托管官方安装包与加密签名更新清单，不含源代码。

## 最新版本：v1.0.1

- **macOS 安装包（Apple Silicon）**：[下载 MacUnlock-1.0.1-arm64.dmg](https://github.com/betnevs/MacUnlock-releases/releases/download/v1.0.1/MacUnlock-1.0.1-arm64.dmg)
  - 首次安装：拖入「应用程序」后，如系统提示无法验证开发者，在终端执行一次 `xattr -cr /Applications/MacUnlock.app` 即可打开。
  - **后续升级无需再手动下载或执行命令**：在 MacUnlock 菜单栏点 `⋯ → 检查更新`，或锁屏后自动静默升级。
- **Android / 鸿蒙伴侣端**：[查看最新版本 APK](https://github.com/betnevs/MacUnlock-releases/releases/latest)
  - 首次覆盖安装正式签名版后，后续可在 App 内「设置 → 检查更新」一键覆盖升级，保留所有配对与后台设置。

### 更新内容
新增 Mac 静默自动更新（Sparkle）、安卓固定正式签名与应用内一键覆盖升级、开会/投屏自动守护、底部半屏临时控制抽屉、冷静蓝开关与解锁耗时刘海提示。
