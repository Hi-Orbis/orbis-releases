# Orbis Releases

[Latest Release](https://github.com/Hi-Orbis/orbis-releases/releases/latest) · [Orbis 官网](https://orbis.4-ox.com/) · [账号与兑换中心](https://orbis.4-ox.com/account/) · [开放连接器 SDK 与开发教程](https://hi-orbis.github.io/orbis-connector-starter/)

本仓库仅用于分发 Orbis 官方预编译客户端安装包（Android 与 iOS），不包含源代码，亦不适用任何开源许可（详见 [LICENSE](LICENSE)）。

## 安装包选择与安装指南

前往 [Latest Release](https://github.com/Hi-Orbis/orbis-releases/releases/latest) 下载当前正式版本：

### Android（`.apk`）

| 架构文件 | 适用设备 |
| --- | --- |
| `arm64-v8a` | 推荐绝大多数现代 64 位 Android 手机与平板 |
| `armeabi-v7a` | 仅适用于旧款 32 位 Android 设备 |

如果不确定设备架构，请优先下载 `arm64-v8a` 安装包。

### iOS（未签名 `.ipa`）

Release 中提供的 `.ipa` 为未签名安装包（Unsigned IPA），需使用自签名侧载工具配合你本人的 Apple ID 签名后安装到 iPhone 或 iPad：

- **AltStore** / **SideStore**：在设备或电脑端导入 `.ipa` 并使用个人 Apple ID 完成签名安装。
- **Sideloadly**：通过 macOS 或 Windows 连接设备，拖入 `.ipa` 并使用 Apple ID 签名安装。

（使用免费个人 Apple ID 侧载的应用通常需每 7 天刷新一次签名。）

## 完整性校验（`SHA256SUMS.txt`）

每个版本均附带 `SHA256SUMS.txt`。安装前可在终端校验安装包哈希值是否与官方发布一致：

```sh
# macOS
shasum -a 256 -c SHA256SUMS.txt --ignore-missing

# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

```powershell
# Windows PowerShell
Get-FileHash .\<安装包文件名> -Algorithm SHA256
```

## 政策与联系

- [使用条款与版权投诉](https://orbis.4-ox.com/terms/) · [隐私政策](https://orbis.4-ox.com/privacy/) · [删除账户](https://orbis.4-ox.com/delete-account/)
- 支持与反馈：[hi.orbisapp@gmail.com](mailto:hi.orbisapp@gmail.com)
- 版权、安全与法务通知：[hi.orbisapp+legal@gmail.com](mailto:hi.orbisapp+legal@gmail.com)

Copyright © 2026 Orbis. All Rights Reserved.
