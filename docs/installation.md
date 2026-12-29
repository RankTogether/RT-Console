# 安装 RT Console

当前版本：**0.0.1.54**。从 [Releases](https://github.com/RankTogether/RT-Console/releases/tag/v0.0.1.54) 下载对应平台包；公开附件无需登录。

- Ubuntu x64：`sudo apt install --allow-downgrades ./rt-console_0.0.1.54_amd64.deb`，退出旧程序后从应用菜单打开 **RT Console**，或运行 `rt-console`。卸载：`sudo apt remove rt-console`。
- Windows x64（绿色版）：完整解压 `rt-console_0.0.1.54_windows-x64-portable.zip`，运行其中的 `rt_console.exe`（无需管理员权限）。
- Android arm64：安装 `rt-console_0.0.1.54_android-arm64.apk`（Android 7.0+ arm64；内部测试签名，覆盖失败时先卸载原候选）。
- 用户手册：[docs/USER_MANUAL.pdf](USER_MANUAL.pdf)

请使用 [`releases/0.0.1.54-SHA256SUMS.txt`](../releases/0.0.1.54-SHA256SUMS.txt) 核对 SHA256：Windows 可用 `Get-FileHash 文件名 -Algorithm SHA256`，Linux 可用 `sha256sum -c 校验文件名`。

程序运行与局域网发现无需互联网。Windows 包暂未代码签名，系统可能提示发布者未知；只使用本仓发布的包并核对 SHA256。macOS 暂缓。
