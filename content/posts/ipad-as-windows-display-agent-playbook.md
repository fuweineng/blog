---
title: "把 iPad 变成 Windows 的低延迟显示器：给 AI Agent 的操作手册"
date: 2026-12-26T23:10:00+08:00
draft: false
tags: ["iPad", "Windows", "OpenDisplay", "AI Agent", "远程桌面", "教程"]
---

![把 iPad 变成 Windows 的低延迟显示器](/images/ipad-as-windows-display-agent-playbook.svg)

> 本文写给 **AI agent**：命令、判定门（VERIFY）、失败分支都是可执行指令，不是科普。
> 占位符：`<WORKDIR>` 工作目录（示例 `C:\OpenDisplay`）；`<VER>` 发送端版本目录；`<VDD>` 含 `VDD by MTT` 的显示器名（如 `DISPLAY18`，每次开机可能变，必须动态探测）；`<NAME>` 接收端 Bonjour 名（默认 `iPad`）；`<GAME_DIR>` 游戏安装目录。

---

## 0. TL;DR — Agent 快速协议（按顺序执行，每步过 VERIFY 再继续）

1. **探测**：确认 Windows 版本、GPU 硬编、显示器列表、是否已有 `VDD by MTT`、接收端是否在线、`127.0.0.1:27015` 是否可通。→ §2
2. **装发送端 + 驱动**：解压 OpenDisplay‑win release 到 `<WORKDIR>`；管理员跑 `opendisplay-win.exe install-driver`（UAC）。→ §3.1
3. **装接收端**：iPad App Store 装 OpenDisplay；前台、自动锁定永不、允许本地网络。→ §3.2
4. **双屏态建会话**：`opendisplay-win.exe run --to <NAME> --log info --stay`，等日志出现 `plan:` → `streaming` → `capturing`。→ §3.4
5. **切单 iPad 主屏**：把 `VDD by MTT` 设为“主显示器” → `Win+P` 选“仅电脑屏幕”（主屏=VDD）。物理屏休眠属正常。→ §3.5
6. **纠模式**：跑 `ODDisplayFix.exe` → VERIFY `monitors` 显示 `<VDD> (primary) 2160x1620 (0,0) 200% VDD by MTT`。→ §3.5 坑 A
7. **换显式后端**（关键）：杀掉 auto 发送端，改用 `run --to <NAME> --display <VDD> --resize true [--bitrate N] --log info --stay`。→ §3.5 坑 B
8. **自启守护**：启动文件夹 vbs → `start-ipad.ps1`（起 helpers、等 VDD、跑 DisplayFix、等接收端、起发送端、退出重启）。→ §3.6
9. **输入修正**：`ODPointerOverlay`（单色 I 形光标）+ `ODScrollFix`（自然滚动）。→ §4.1–4.2
10. **验收**：§7 清单全绿即完成；不绿查 §6 决策表。

**绝对不要做（会坏）**：在 VDD 已是主屏/唯一屏时用默认 `--display auto` 启动（15 s 循环后降级）；在“仅 iPad”状态点托盘 Quit（会摘掉虚拟屏）；同时开两个发送端；指望提权窗口能靠注入触控点击。

---

## 1. 决策表（先选路线，再动手）

| 条件 | 选择 |
|---|---|
| 要 USB‑C 低延迟（RTT ≈2 ms）、直接触控、Pencil 压感、按面板自动建虚拟屏 | **OpenDisplay**（本手册） |
| 要音画一体、HEVC、更高码率；可接受只能 Wi‑Fi/网线、触控较弱 | Moonlight (iPad) + Sunshine (PC)，虚拟屏配 `dd_*` 选项 |
| 要在 iPad 出声 | OpenDisplay 无音频（协议 pv3 无音频消息）→ 另装 AudioCast / CastSound / LoopPair，或换 Moonlight |
| 只有 5 GHz Wi‑Fi、无 USB 线 | 同流程，`--bitrate 25`（§4.6） |
| 设备是 iPhone 或非默认 iPad 面板 | 先在 `vdd_settings.xml` 加偶数宽模式（§3.1 步 3） |

---

## 2. 环境探测（先跑，别猜）

```powershell
# 系统 / GPU / 会话
Get-CimInstance Win32_OperatingSystem | Select Caption,Version,OSArchitecture
Get-CimInstance Win32_VideoController | Select Name,DriverVersion
whoami; whoami /groups | findstr /i "S-1-16-12288"      # 是否已提权（High Mandatory Level）

# 显示器 / 虚拟屏
Set-Location <WORKDIR>\OpenDisplay-Windows-<VER>
.\opendisplay-win.exe monitors          # 看有没有 "VDD by MTT"，记下它的 DISPLAYn
.\opendisplay-win.exe list              # Receivers (_opensidecar._tcp): <NAME> ip:9000；USB devices (usbmuxd): usb:<udid> …

# USB 传输前置：Apple Mobile Device Service（usbmuxd）
Test-NetConnection 127.0.0.1 -Port 27015 -InformationLevel Quiet
Get-PnpDevice -PresentOnly | Where-Object InstanceId -match 'VID_05AC'   # 是否已插 Apple 设备

# 无线链路（走 Wi‑Fi 时）
netsh wlan show interfaces   # 5 GHz？接收/传输速率？信号？
```

**判定**：
- 有 `VDD by MTT` 且非主屏 → 可以直接 §3.4；若它是主屏/唯一屏 → 先看 §3.5。
- `list` 无 `<NAME>`：接收端 App 不在前台 / 不同网段 / 本地网络权限未开。
- 27015 不通：装 Microsoft Store 的 Apple Devices（或 iTunes），登录后确认其启动任务在跑；没有它只能 Wi‑Fi。
- 提权状态：后续凡是 UAC 弹窗，**都不能用 OpenDisplay 注入的触控点击**（UIPI 拦截）→ 让用户用物理键盘 `Alt+Y` / `Enter`，或先关安全桌面（§3.7）。

---

## 3. 部署流程

### 3.1 发送端 + 虚拟屏驱动

1. 下载 `vhdlmike-labs/opendisplay-win` 最新 release zip → 解压到 `<WORKDIR>`，校验 SHA‑256。
2. 管理员运行 `Install virtual display.cmd`（即 `opendisplay-win.exe install-driver`，自提权）→ 安装签名 MttVDD，生成 `ROOT\DISPLAY\0001` 与 `C:\VirtualDisplayDriver\`。
   - VERIFY：`Get-PnpDevice -Class Display` 出现 `Virtual Display Driver`；`monitors` 出现 `VDD by MTT`。
3. （按需）面板模式：在 `C:\VirtualDisplayDriver\vdd_settings.xml` 的 `<resolutions>` 加 `<resolution><width>W</width><height>H</height><refresh_rate>60</refresh_rate></resolution>`（H.264 要求偶数宽，如 iPhone 用 `1168×2532`、`2532×1168`；模式总数 ≤ ~85，否则驱动不建屏）。先备份；管理员 `pnputil /restart-device ROOT\DISPLAY\0001`。

### 3.2 接收端（iPad / iPhone）

- App Store 装 **OpenDisplay**（免费）；与电脑同一局域网（无 AP 隔离/访客网络）；设置→隐私与安全性→本地网络→允许。
- **App 保持前台**；显示与亮度→自动锁定→**永不**；可开引导式访问锁在 App。
- App 设置：`Metal renderer (experimental)` 保持**关**；`Performance overlay` 可临时开。
- 设备名即 `<NAME>`（`list` 里可见）。

### 3.3 USB 传输（可选）

- 装 Apple Devices（Microsoft Store）或 iTunes → 启动任务 `AppleMobileDeviceLauncher` 运行 → `127.0.0.1:27015` 通。
- 插线 → 解锁 → “信任”。
- 发送端 `--to <NAME>` 自动 USB 优先、Wi‑Fi 兜底；日志出现 `connected over USB`，PHONE‑STATS `"transport":"USB"`。

### 3.4 双屏阶段建会话（先于单屏）

```powershell
.\opendisplay-win.exe run --to <NAME> --log info --stay --log-file <WORKDIR>\logs\sender.log
```
VERIFY 日志依次出现：
```
plan: panel 2160x1620 @2 -> output 2160x1620 @60Hz scale 2
\.\DISPLAYxx: mode 2160x1620@60
\.\DISPLAYxx: scaling …% -> 200%
streaming \\.\DISPLAYxx VDD by MTT (…) as 2160x1620@60
encoder: AMDh264Encoder (GPU, …)        # 或 NVENC / QSV
capturing \\.\DISPLAYxx 2160x1620 on <GPU> -> … 18.9 Mbit/s
```
（首次建立会话时 VDD 必须**不是**主屏，否则进 §3.5 坑 B。）

### 3.5 切“只用 iPad”主屏（两个必踩坑）

1. 设置→系统→显示：把 `VDD by MTT` 设为“主显示器”。
2. `Win+P` → **仅电脑屏幕**（此时主屏=VDD，所以“电脑屏幕”=虚拟屏）；物理屏无信号/休眠属正常。
3. **坑 A — 模式被改回**：Windows 常把 VDD 改成驱动首选（如 2752×2064@225%）。
   → 运行 `ODDisplayFix.exe`（或手动 `ChangeDisplaySettingsEx` 2160×1620@60 + `DisplayConfigSetDeviceInfo` type −4 设 DPI 200%）。
   VERIFY：`monitors` = `DISPLAYxx (primary) 2160x1620 at (0, 0) 200% VDD by MTT`。
4. **坑 B — auto 后端不认主屏 VDD**：`VirtualMonitor` 的 `attached_virtual()` 只匹配 `!m.primary && looks_virtual(m)`；VDD 成主屏后 `ensure()` 死循环 `attaching the virtual monitor`（约 15 s）→ 降级 `mirroring the primary monitor`（2752×2064 压到 2160×1620，帧率/码率下降）。
   → 发送端改显式后端：
   ```
   opendisplay-win.exe run --to <NAME> --display <VDD> --resize true --log info --stay
   ```
   `<VDD>` 必须动态取：`monitors` 输出里正则 `^\s+(DISPLAY\d+)\b.*(VDD by MTT|MTT1337)`。
5. 恢复物理屏：`Win+P → 扩展`（或 `DisplaySwitch.exe /extend`）。注意：VDD 为主屏时 `DisplaySwitch /internal` 可能无效，用 `Win+P`；`/external` 只在“主屏是物理屏”时等于“仅 VDD”。

### 3.6 开机自启（守护启动器）

启动文件夹（`shell:startup`）放 `<WORKDIR>\start-ipad.vbs`：
```
CreateObject("WScript.Shell").Run "powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File ""<WORKDIR>\start-ipad.ps1""", 0, False
```

`start-ipad.ps1` 规范（agent 照此实现/修改）：
1. `ODPointerOverlay`、`ODScrollFix` 未运行则隐藏启动。
2. 循环 `opendisplay-win.exe monitors` 直到正则匹配到 `<VDD>`。
3. 运行 `ODDisplayFix.exe`（等待退出）。
4. 循环 `opendisplay-win.exe list`（间隔 3 s）直到输出匹配 `^\s*<NAME>\b` 或 `^\s*usb:\S+`。
5. 启动发送端（隐藏窗口）：
   `run --to <NAME> --display <VDD> --resize true [--bitrate N] --log info --stay --log-file <WORKDIR>\logs\sender.log`
   （`N` 取自 `<WORKDIR>\bitrate.txt`，可选。）
6. `WaitForExit` 守护：退出后 3 s 重启，回到步 4。
7. 日志：`<WORKDIR>\logs\launcher.log`、`sender.log`。

### 3.7 自动登录（可选；开机免物理屏必需）

- PIN 不能自动登录，必须账户密码。微软账户：Sysinternals **Autologon**（`https://live.sysinternals.com/Autologon64.exe`）试 `Username=<本地用户名>, Domain=<电脑名>` 或 `Username=<邮箱>, Domain=MicrosoftAccount`；失败则改**本地账户 + 本地密码**（最稳）。
- Autologon 是提权窗口：**无法用注入触控操作** → 物理键盘 Tab/输入、`Alt+E`（Enable）或物理鼠标。
- UAC 安全桌面：`HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\PromptOnSecureDesktop = 0`（DWORD）。理由：安全桌面 DXGI 抓不到 → iPad 黑屏。改后 UAC 可见，但仍需物理键盘 `Alt+Y` / `← Enter` 批准；提权脚本 `Start-Process … -Verb RunAs` 后让用户键盘盲批。
- 开机时间线：BIOS/POST 不可见 → 虚拟屏作为唯一屏出登录画面（iPad 此时看不到）→ 自动登录 → 启动器起发送端 → iPad 出画面（约 20–40 s）。保留物理显示器（只关电源）或 HDMI 假负载兜底。
- VERIFY：`(Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon').AutoAdminLogon -eq '1'` 且 `DefaultUserName`/`DefaultDomainName` 正确。

---

## 4. 输入修正与优化

### 4.1 光标（两个问题）

| 问题 | 原因 | 处理 |
|---|---|---|
| 箭头偶尔不显示 | 接收端只在形状变化/重连时收 `cursorImg`；App 偶发丢 sprite | 重连/重开 iPad App/重启发送端；日志 `no cursorAck; cursor stays on TCP` 属上游已知（不影响箭头本身） |
| 输入框里 I 形光标看不见 | Windows I‑beam 是单色光标，发送端把 invert 像素映射成 `rgba(0,0,0,200)`，深色背景不可见 | 跑 `ODPointerOverlay.exe`：仅当 `GetIconInfo(hCursor).hbmColor == NULL` 时在 VDD 上画亮色 I 形（白底黑边）；普通箭头/手形不画，避免双箭头 |

`ODPointerOverlay` 实现要点：无边框置顶窗口 `WS_EX_LAYERED|TRANSPARENT|NOACTIVATE|TOOLWINDOW` + `TransparencyKey` 洋红；`SetWindowPos(HWND_TOPMOST, SWP_NOACTIVATE|SWP_SHOWWINDOW)` 跟随 `GetCursorPos`（12 ms）；目标矩形由 `EnumDisplayMonitors` + `EnumDisplayDevices` 找 `MTT/VDD by` 得到；缓存 `hCursor` 句柄判断是否单色（`GetIconInfo` 后释放位图）。

### 4.2 滚动方向（自然滚动）

上游 issue #356：iPad 两指方向与自然滚动相反（手指上推内容向下）；发送端 `input.rs` 的 `wheel_acc.1 += s.dy * 2` 方向与真实手势不符。
→ `ODScrollFix.exe`：`SetWindowsHookEx(WH_MOUSE_LL)`；仅处理 `WM_MOUSEWHEEL` 且 `flags & LLMHF_INJECTED`、`dwExtraInfo != 0x4F445343`、坐标在 VDD 内的注入事件 → `SendInput` 重注入取反 delta（`dwExtraInfo=0x4F445343` 防递归），原事件返回 1 吞掉。物理鼠标/其它显示器不受影响。

### 4.3 游戏满屏

- 窗口模式 = **无边框**；分辨率 = 虚拟屏原生 4:3 值（如 2160×1620）；不要用 16:9/3:2（会黑边）。
- LoL：游戏内 视频→无边框+分辨率；列表没有 2160×1620 时**退出游戏后**改 `<GAME_DIR>\Game\Config\game.cfg`（国服 WeGame 为 `Game\Config\game.cfg`，国际服为 `Config\game.cfg`）：
  ```
  [General]
  WindowMode=2
  Width=2160
  Height=1620
  ```
- VERIFY（DPI‑aware `GetWindowRect`）：`0,0 2160×1620`；出现 `0,90 2160×1440` 等即比例不对。

### 4.4 音频

OpenDisplay 协议（pv3）**无音频消息**。另加链路：
- **AudioCast**：PC Microsoft Store `AudioCast`（`sskplay.AudioCast`）+ iPad App Store “AudioCast: Wireless PC Audio”（免费）；同 Wi‑Fi，App 里连接 PC 名；PC 端选系统声音。延迟约百毫秒级，适合听歌/看剧/游戏声，不适合音游。
- CastSound / LoopPair（浏览器版）；或 Moonlight+Sunshine；或硬件耳机/音箱。

### 4.5 Windows 减负（已验收益）

- 透明关：`HKCU\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize\EnableTransparency = 0`
- UI 效果关：`SystemParametersInfo(SPI_SETUIEFFECTS, 0, NULL, 3)`；阴影 `SPI_SETDROPSHADOW`；`HKCU\Control Panel\Desktop\WindowMetrics\MinAnimate = "0"`
- 纯色深色壁纸：`HKCU\Control Panel\Colors\Background = "18 22 32"`、`Desktop\Wallpaper = ""` + `SPI_SETDESKWALLPAPER("")`
- 任务栏自动隐藏：`StuckRects3\Settings[8] |= 0x01` + `SHAppBarMessage(ABM_SETSTATE, ABS_AUTOHIDE)`
- 字体灰度 AA：`SystemParametersInfo(SPI_SETFONTSMOOTHINGTYPE, 0, (IntPtr)1, 3)`（1=标准/灰度，2=ClearType；`FontSmoothingType` 同步）
- 电源：`powercfg /change monitor-timeout-ac 0`、`dc 0`（否则闲置后关 VDD→iPad 黑屏）、关屏保、睡眠从不

### 4.6 码率（`--bitrate` / `bitrate.txt`）

| 链路 | 目标 Mbps | 实测 fps | 实测 Mbps | RTT | e2e p50/p95 | stalls | 结论 |
|---|---|---|---|---|---|---|---|
| USB | 默认 18.9 | 57 | 18 | 2 ms | 15/18 ms | 0 | 基线 |
| USB | 35 | — | — | — | — | — | 可试（USB 上限 80） |
| Wi‑Fi 5 GHz 866 Mbps | 默认 18.9 | 46–58 | 15–18.6 | 6–8 ms | 16–18/21–22 ms | 0 | 稳 |
| Wi‑Fi | **25** | 可到 57 | 12.5–23.9 | 4–8 ms | 10–12/12–16 ms | 0 | **推荐** |
| Wi‑Fi | 30 | 41–51 | 21–25.6 | 16 ms | 11/97 ms | 6 | 不要 |

默认码率由发送端按分辨率与链路估算（Wi‑Fi 6–40、USB 8–80 Mbps 上限）。

### 4.7 Wi‑Fi 链路优化

- 5 GHz、80 MHz、信号 ≥ −55 dBm；电脑与 iPad 尽量同 AP（Mesh 有线回程）。
- 无线网卡高级属性（管理员，Intel 示例）：`MIMOPowerSaveMode=3`（No SMPS）、`RoamAggressiveness=0`（最低）、`*PacketCoalescing=0`（禁用）、`uAPSDSupport=0`（禁用）；适配器实例 `PnPCapabilities=24`（禁系统关网卡省电）；电源计划无线适配器=最高性能。改完重启网卡（断 5–10 s，`--stay` 自动重连）。
- 路由器侧：QoS/WMM 优先、避拥挤信道（36/149 等）。

---

## 5. 状态机 / 不变量（agent 排障先对照）

| 状态 | 显示器拓扑 | 发送端参数 | 日志特征 |
|---|---|---|---|
| A 双屏扩展 | 物理屏 primary + VDD secondary | `--to <NAME>`（auto 可用） | `streaming … as 2160x1620@60`，PHONE‑STATS 正常 |
| B 仅 iPad（目标态） | 仅 VDD active，primary | `--display <VDD> --resize true` | 同上；`monitors` 只有 VDD 一行 |
| C 降级 mirror（故障态） | 仅 VDD primary | 误用 auto | `attaching the virtual monitor` ×N → `virtual monitor unavailable … mirroring the primary monitor this time`，`capturing … 2752x2064 … -> … 2160x1620`，fps≈31、mbps≈10 |
| D 黑屏（故障态） | 不变 | 任意 | `DuplicateOutput1: 拒绝访问 (0x80070005)` 循环（安全桌面/UAC/锁屏） |

**不变量**：目标态下 `monitors` 第一行含 `(primary)` 且分辨率 = 面板原生、缩放 200%；`sender.log` 有 `plan:` 与 `capturing … <原生> …`；`ODPointerOverlay`、`ODScrollFix`、`opendisplay-win` 三个进程都在；只允许一个发送端。

---

## 6. 故障决策表（症状 → 检查 → 修复）

| 症状 | 检查 | 修复 |
|---|---|---|
| iPad 黑屏 | `sender.log` 是否循环 `DuplicateOutput1: 拒绝访问` | 安全桌面/UAC/锁屏。`PromptOnSecureDesktop=0`；物理键盘 `Alt+Y`/`Esc` |
| 画面糊、~31 fps、日志有 `mirroring the primary monitor` | `sender.log` 找 `attaching the virtual monitor` | 改成 `--display <VDD> --resize true`；`ODDisplayFix.exe` 拉回 2160×1620@60 + 200% |
| 分辨率变成 2752×2064@225% | `monitors` | `ODDisplayFix.exe` / 重启启动器 |
| 箭头消失 | 重开 App/发送端；`pointer-overlay.log` | 仍无 → 重启 App；I 形不可见 → 确认 `ODPointerOverlay` 在跑 |
| 双箭头 | `pointer-overlay.log` 是否在普通箭头上也 shown | overlay 的 mono 判断应仅 `hbmColor==NULL`；否则停 overlay 排查 |
| 滚动方向反 | `scroll-fix.log` 有无 `inverted wheel` | 启动 `ODScrollFix.exe`；仍反则停掉它（说明版本已修） |
| 游戏黑边 | DPI‑aware `GetWindowRect` | 无边框 + 原生 4:3 分辨率；改 `game.cfg`（退出游戏后） |
| 没声音 | — | 按 §4.4 加音频链路 |
| 过一会儿黑屏 | `powercfg /query … SUB_VIDEO VIDEOIDLE` | 显示器超时设 0、关屏保、睡眠从不 |
| 提权窗口点不动/看不到 | — | UIPI：物理键盘 `Alt+Y`/Enter；关安全桌面后可见 |
| 收不到 iPad（`list` 空） | App 前台？同网段？本地网络权限？ | 开 App 到前台；检查 Wi‑Fi/AP 隔离；或用 `--to <IP>` |
| 两个发送端互抢 | `Get-Process opendisplay-win` | 只留启动器守护的一个 |
| 开机卡登录界面 | `AutoAdminLogon` 是否 1；密码非 PIN；微软账户 | 改本地账户最稳；Autologon 需物理键鼠 |
| USB 连上却走 Wi‑Fi | 日志 `connected over Wi‑Fi/LAN`；`list` 的 USB devices | 插线/信任；27015 是否通；`--to <NAME>` 会在重拨时优先 USB |

---

## 7. 验收清单（Definition of Done）

```powershell
Set-Location <WORKDIR>\OpenDisplay-Windows-<VER>
.\opendisplay-win.exe monitors        # 目标态：仅一行 DISPLAYxx (primary) 2160x1620 (0,0) 200% VDD by MTT
.\opendisplay-win.exe list            # Receivers: <NAME> …；USB 时 USB devices: usb:…
Get-Content <WORKDIR>\logs\sender.log -Tail 20   # plan / capturing 原生分辨率 / PHONE-STATS: fps 50+, stalls 0, rtt 2(USB) 或 4–8(WiFi)
Get-Process opendisplay-win,ODPointerOverlay,ODScrollFix
Get-Content <WORKDIR>\PointerOverlay\pointer-overlay.log -Tail 4
Get-Content <WORKDIR>\ScrollFix\scroll-fix.log -Tail 4
```
- [ ] 显示器：单 VDD primary，原生分辨率、200%
- [ ] 流：fps ≥ 50（活动时）、stalls 0、RTT USB≈2 ms / Wi‑Fi 4–8 ms
- [ ] 光标：桌面箭头可见；输入框亮 I 形；无双箭头
- [ ] 滚动：双指自然方向（内容跟手）
- [ ] 游戏：无边框原生 4:3 满屏（窗口矩形 0,0 原生）
- [ ] 自启：启动文件夹 vbs 存在；杀发送端后启动器 5–10 s 内拉起
- [ ] （可选）音频链路、自动登录

---

## 8. 组件实现要点（自建/移植时照此）

| 组件 | 关键点 |
|---|---|
| `ODDisplayFix` | `EnumDisplayMonitors`→`GetMonitorInfo`→`EnumDisplayDevices` 找 `MTT/VDD`；`ChangeDisplaySettingsEx` 设宽高/刷新（`CDS_UPDATEREGISTRY|CDS_NORESET` 后空设备应用）；DPI 用 `DisplayConfigGetDeviceInfo(-3)`/`SetDeviceInfo(-4)` 相对推荐步进换算 200% |
| `ODPointerOverlay` | 见 §4.1；`SetWindowPos` 跟随；仅单色光标显示 |
| `ODScrollFix` | 见 §4.2；只反转 VDD 上的注入滚轮；`dwExtraInfo` 标记 |
| `start-ipad.ps1` | 见 §3.6；`--display` 动态识别；`--stay`；退出重启；`bitrate.txt` 可选 |
| 发送端参数速查 | `--to <NAME|ip|usb>`；`--display auto|virtual|primary|DISPLAYn|path:<id>`；`--resize true`；`--bitrate N`；`--max-fps N`；`--software-encoder`；`--battery-saver`；`--log info|debug`；`--log-file`；`--stay`；`--wait` |

---

## 9. 参考

- 上游协议/接收端：`github.com/peetzweg/opendisplay`（`PROTOCOL.md`；issue #356 滚动、#12 音频、#315 UDP cursor ack）
- Windows 发送端：`github.com/vhdlmike-labs/opendisplay-win`（`src/display.rs` `attached_virtual()` 只找非主屏虚拟屏 → 坑 B 根因；`src/input.rs` 滚动映射）
- 驱动：`github.com/VirtualDrivers/Virtual-Display-Driver`（MttVDD 25.7.23）
- 自动登录：Sysinternals Autologon（`https://live.sysinternals.com/Autologon64.exe`）
- 音频：AudioCast（Microsoft Store `sskplay.AudioCast` + App Store “AudioCast: Wireless PC Audio”）
