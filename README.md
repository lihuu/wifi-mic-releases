# wifi-mic

把安卓手机变成 Mac / Windows 的局域网无线麦克风 —— 电脑装客户端，手机装 App，连同一个 Wi-Fi 即可。这个仓库只放**公开发布的安装包和 App 内自动更新清单**（`latest.json`）。

## 下载

**最新版固定下载页：** <https://github.com/lihuu/wifi-mic-releases/releases/latest>

| 文件 | 给谁 |
| --- | --- |
| `WiFiMic-<版本>-all.zip` | 全家桶：三端安装包 + VB-CABLE 驱动原包 + 安装说明（推荐第一次装选它） |
| `WiFiMic-<版本>.apk` | 手机端 · 安卓 10 / API 29 及以上 |
| `WiFiMic-Setup-<版本>-x64.exe` | 电脑端 · Windows 10 / 11 64 位 |
| `WiFiMic-<版本>-macOS.pkg` | 电脑端 · Mac（macOS 13.0+，仅 Apple Silicon M 系列芯片） |

## 安装（三步）

1. 下载 **all.zip** 解压（或按平台单独下对应的包）。
2. 装电脑端：
   - **Mac**：打开 `.pkg`。未签名包会被系统拦，去「系统设置 → 隐私与安全性 → 仍要打开」；或终端跑 `sudo installer -pkg <pkg路径> -target /`。装完在菜单栏 WiFiMic 里允许「本地网络」、点「设为系统默认麦克风」。
   - **Windows**：运行 `.exe`，遇到蓝色 SmartScreen 点「更多信息 → 仍要运行」。**还要装压缩包里的 VB-CABLE 虚拟声卡**（管理员运行 `VBCABLE_Setup_x64.exe` → Install Driver），装完**重启**。
3. 装手机端 `WiFiMic-<版本>.apk` → 按 App 顶部引导给权限 → 手机和电脑连**同一个 Wi-Fi** → 首次连接两边核对 **6 位配对码**。

**完整图文步骤（含授权、常见问题、卸载、反馈）：** [INSTALL.md](INSTALL.md)

## 更新

装好之后，App / 桌面端的「检查更新」会读本仓库的 `latest.json`（`releases/latest/download/latest.json`），有新版本时直接提示。
