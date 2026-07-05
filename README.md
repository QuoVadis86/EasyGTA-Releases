# EasyGTA Lite

GTA 5 快捷键工具 — .NET Framework 4.8 WinForms 单文件 exe，无需安装任何运行时。

Windows 10/11 双击运行，自动请求管理员权限。

## 功能

| 功能 | 说明 |
|------|------|
| 🛡️ 网络锁 | WinDivert 拦截 UDP 6672，阻止新玩家加入，已有玩家不受影响 |
| 📡 游戏卡单 | 自动丢包 12 秒，GTA 进程不卡死，到期自动恢复网络 |
| 🔒 战局锁 | 写入 startup.meta 限制 RPF 加载，实现单人战局，支持密码 |
| 💤 挂机防踢 | 虚拟手柄右摇杆脉冲，自动检测用户活动，后台/AFK 时防踢 |
| 🔥 一键点火 | 开门+启动引擎，支持正/反方向 |
| 🌐 网络限制 | 防火墙规则阻断/恢复 GTA 网络，支持超时自动恢复 |
| 💀 干掉GTA | 一键杀掉 GTA5/BE/Rockstar 进程 |
| ⏱ 计时器 | 透明悬浮计时器，可拖拽/缩放/改色 |
| 🎯 准星 | 透明悬浮准星，自动居中 GTA 窗口 |

## 下载

[Releases](https://github.com/QuoVadis86/EasyGTA-Releases/releases) → 下载最新版 `EasyGTA-Lite.exe`

以管理员身份运行即可。

## 自动更新

软件内置更新检查（设置页 → 检查更新/📥 更新），检测到新版本后自动下载替换重启。

## 反馈

有建议或问题？[提一个 Issue](https://github.com/QuoVadis86/EasyGTA-Releases/issues/new)

## 构建

```powershell
dotnet publish -c Release -p:Lite=true
```
