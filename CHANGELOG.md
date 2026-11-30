# Changelog / 更新记录

## 0.15.0

- 将 HONOR MagicBook Pro 16 2025（DRB-P / BIOS 3.04）加入平台适配；固件模式、风扇、充电、Fn、触摸板、麦克风指示灯、显卡切换、Histen 音效与色彩入口按机型与 BIOS 检查开放。
- 固件控制改按 SMBIOS 机型与 BIOS 版本检查，界面显示当前设备；ACPI HWMI 实例优先使用 HWMI_0，并兼容 HWMI 与多个 HWMI_* 方法块。
- 修复 DRB-P 切换 HUNTER 时风扇偏好读回不一致导致模式回滚；现在带重试恢复偏好，固件保留其他档位时仍保持 HUNTER 并显示实际读回。
- 适配 DRB-P 风扇档位：按机型检测档位读回寄存器（DRB-P 使用 7/0B，DRA-XX 保持 7/0D）；仍不一致时写入五档学习并持久化“档位 → 固件读回值”映射，HUNTER 切换与手动档位按该映射校验与显示。
- DTT 场景写入与 NVIDIA 频偏仍限已验证的 Core Ultra 5 125H / RTX 4060 配置，DRB-P 的 225H / 5060 配置不启用这两项。
- HONOR MagicBook Pro 16 2025 (DRB-P / BIOS 3.04) added to platform adaptation; firmware modes, fans, charging, Fn, touchpad, microphone indicator, GPU switching, Histen audio and color entry points open after per-model and per-BIOS checks.
- Firmware controls now check the SMBIOS model and BIOS version, and the UI shows the current device. ACPI HWMI instance matching prefers HWMI_0 and accepts HWMI or several HWMI_* method blocks.
- Fixed HUNTER switching on DRB-P rolling back when the fan-preference readback differs; the preset is retried, and HUNTER stays active with the firmware-reported preset when the firmware keeps another one.
- Adapted DRB-P fan presets: the readback register is detected per model (DRB-P uses 7/0B; DRA-XX keeps 7/0D). If the value still differs, all five presets are written once to learn and persist a level-to-readback map; HUNTER switching and manual presets verify and display through that map.
- Scene DTT writes and NVIDIA offsets remain limited to the verified Core Ultra 5 125H / RTX 4060 configuration; the DRB-P 225H / 5060 configuration does not enable them.

## 0.14.5

- 安装器自动检查 DRA-XX / TMA2024 的本机原厂 ICC 与 sRGB、P3 校准 XML，导入结果显示在安装完成页。
- Setup detects local factory ICC profiles and sRGB/P3 calibration XML on DRA-XX / TMA2024 and reports the import result on completion.

## 0.14.4

- 安装与卸载窗口适配高 DPI 和较小屏幕。说明可滚动，底部按钮随窗口排版。
- Setup and uninstall windows adapt to high DPI and smaller screens, with scrollable instructions and a layout that keeps the action buttons visible.

## 0.14.3

- Runtime logs rotate at 2 MiB with three files per stream. Logs not updated for 14 days are removed. Recovery records and calibration backups are retained.
- 日志自动滚动并清理旧文件，恢复记录与校准备份保留。

## 0.14.2

- Single-file bilingual setup and uninstaller; preserves preferences and local calibration, registers sign-in startup.
- Specific OEM applications / service names and live service detection in the migration tutorial.
- Handles Fn+P denied-power event 0x2A6, including battery use; centers warning text; fixes the color-reapply allowlist after refresh-rate changes.
- 新增双语单文件安装与卸载程序、具体原厂服务迁移清单，修复拔电 Fn+P 提示与浮窗文字对齐。

## 0.14.1

- Centered the tutorial using the internal dialog width resource; improved theme contrast and expanded usage steps.
- Documented per-feature configuration support; limited the verified DTT policy table to 125H.
- Kept network profile names and identifiers unchanged when translating status messages.
- 修复教程居中与说明文字对比度，增加各功能使用步骤和同型号不同配置的支持说明。

## 0.14.0

- First-launch tutorial, update notes and About page; foreground opens only.
- Chinese and English UI, including settings, status, tray and notifications.
- Slower native page transitions: 320 ms fade and 380 ms translation, following Windows animation preferences.
- Twelve additional game process rules including CS2, League of Legends, PUBG, CrossFire, Genshin Impact and Star Rail. Excludes launchers and common helper processes from automatic game sessions.
- Installation and migration guides; auditable OEM software cleanup script; public builds omit device calibration data and support local import.

- 新增首次启动教程、更新记录、关于页及中英文界面。
- 页面动画放慢，保留 Windows 关闭动画时的即时切换。
- 补充常见游戏主进程，排除启动器和辅助进程误触发。
- 提供安装迁移指南、原厂软件清理脚本与本机校准导入工具。

## 0.13.7

- Histen speaker / headphone settings and Fortemedia single-person, group and ambient microphone pickup modes.
- Function-specific OSD icons and reasons for denied performance changes.
- Read-back HUNTER fan levels; rejected manual changes preserve automatic mode.
- Automatic performance keeps a recognized running game across focus changes, with a 45-second process-gap grace period.
- Fixed nullable JSON status parsing and added WinUI navigation transitions.
