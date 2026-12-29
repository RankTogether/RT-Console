# RT Console

设备管理与 MCAP 视频 / IMU 数据回放工具，支持 Ubuntu、Windows 和 Android。

本仓库提供公开说明、用户手册与软件下载。

<!-- release-downloads:start -->
当前版本：**0.0.1.53 预发行**。

| 平台 | 下载 |
| --- | --- |
| Ubuntu x64 | [DEB 安装包](https://github.com/RankTogether/RT-Console/releases/download/v0.0.1.53/rt-console_0.0.1.53_amd64.deb) |
| Windows x64（绿色版） | [ZIP 下载](https://github.com/RankTogether/RT-Console/releases/download/v0.0.1.53/rt-console_0.0.1.53_windows-x64-portable.zip) |
| Android arm64 | [APK 安装包](https://github.com/RankTogether/RT-Console/releases/download/v0.0.1.53/rt-console_0.0.1.53_android-arm64.apk) |
| 用户手册 | [在线阅读 / PDF 下载](docs/USER_MANUAL.pdf) |
<!-- release-downloads:end -->

[全部版本](https://github.com/RankTogether/RT-Console/releases) · [安装说明](docs/installation.md) · [设备连接](docs/devices.md) · [数据回放](docs/playback.md) · [用户手册（PDF）](docs/USER_MANUAL.pdf) · [SHA256 校验](releases/0.0.1.53-SHA256SUMS.txt) · [第三方声明](licenses/player-NOTICE.txt)

- 在局域网中发现 RTCamera Hub、打开预览网页、配置 Wi-Fi，并独立定位设备。
- 在同一窗口中打开 MCAP，查看视频、IMU 曲线、MGE 夹角与纳秒时间对齐。
- Windows 暂未代码签名；Android 为 internal-debug 签名；macOS 暂缓。

## 版本来源

[0.0.1.53 更新说明](releases/0.0.1.53.md) · [来源与哈希清单](releases/0.0.1.53-manifest.json)

公开标签固定本仓发布文档，GitHub 自动提供的 Source code ZIP / tar.gz 仅含文档。应用构建来源由每版 `releases/*-source.json` 和 `releases/*-manifest.json` 中的 `source_revision` 追溯。应用源码及构建记录由团队在私有仓维护。
