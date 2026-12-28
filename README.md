<div align="center">

<img src="https://bydjpe.winos.me/home/images/p1/logo.png" alt="BYDJ PE Logo" width="96" height="96" />

# BYDJ PE For ARM

**Free, Ad-Free Windows ARM64 PE Maintained Since January 1, 2024**
**免费无广告的 Windows ARM64 PE · 自 2024 年元旦起持续维护**

<p>
  <a href="https://bydjpe.winos.me/en/"><img src="https://img.shields.io/badge/Website-bydjpe.winos.me-f3d34a?style=flat-square&labelColor=262822" alt="Official Website" /></a>
  <a href="https://github.com/bydjpe-support/BYDJPE/releases"><img src="https://img.shields.io/badge/Releases-GitHub-262822?style=flat-square&logo=github" alt="GitHub Releases" /></a>
  <img src="https://img.shields.io/badge/Architecture-ARM64%20(Windows%20on%20ARM)-0078d4?style=flat-square" alt="ARM64" />
  <img src="https://img.shields.io/badge/Maintained%20Since-2024--01--01-2e7d32?style=flat-square" alt="Maintained Since 2024-01-01" />
  <img src="https://img.shields.io/badge/Price-Free%20%26%20Ad--Free-6e5a10?style=flat-square" alt="Free and Ad-Free" />
</p>

<p>
  <strong>Language:</strong>
  <a href="#english">English</a> ·
  <a href="#简体中文">简体中文</a>
</p>

<p>
  <strong>Official Website (7 Languages):</strong>
  <a href="https://bydjpe.winos.me/">简体中文</a> ·
  <a href="https://bydjpe.winos.me/zh-tw/">繁體中文</a> ·
  <a href="https://bydjpe.winos.me/en/">English</a> ·
  <a href="https://bydjpe.winos.me/ja/">日本語</a> ·
  <a href="https://bydjpe.winos.me/ko/">한국어</a> ·
  <a href="https://bydjpe.winos.me/es/">Español</a> ·
  <a href="https://bydjpe.winos.me/ru/">Русский</a>
</p>

<img src="https://bydjpe.winos.me/home/images/releases/v4-0-4-1.png" alt="BYDJ PE V4.0.4 Desktop Screenshot (Windows 11 26H1 ARM64)" width="880" />

</div>

---

<a id="english"></a>

## English

**BYDJ PE** (formerly **CNBYDJ PE / 筑梦顶针**) is a free, ad-free, non-profit **Windows PE (WinPE)** maintenance environment built specifically for **Windows on ARM (ARM64)** devices.

Initiated in **November 2023**, announced on Coolapk on **December 25, 2023**, and publicly released since **January 1, 2024**, BYDJ PE is one of the earliest and longest-continuously-maintained full-featured ARM64 Windows PE projects. It preserves a near-stock Windows desktop experience with independently extracted x86/x64 emulation, four parallel Windows 10/11 kernels, and a dedicated Vision-Assist Edition (`V4.0.4-VI`).

### Key Highlights

1. **Four Parallel Kernels, Verified Across 13 Platforms**: Maintains Windows 10 22H2 and Windows 11 23H2 / 24H2 / 26H1 side by side. All 13 ARM platform categories below have been verified in real-world community testing, not just on paper or in virtual machines.
2. **Native Desktop & Full x86 / x64 Emulation**: Preserves the native Start menu, File Explorer, core Windows components, and registry configuration. All Win11 kernels include the independently extracted x86 & x64 emulation stack (Win10 kernel supports x86 emulation only), delivering a maintenance experience comparable to traditional x86 PE.
3. **Complete Hardware & Display Support**: After injecting matching device drivers via the official installer, supports **Wi-Fi, Bluetooth, audio output, battery status, and GPU drivers**, alongside **BitLocker** and **Microsoft BlackLotus** security update compatibility. All active builds also support **driverless automatic screen rotation** and **WinXShell** quick display controls.
4. **All-in-One Official PE Installer**: Auto-detects system language to install PE into the local `C:` drive boot menu, create or update bootable USB / external HDD drives, repair missing boot entries, inject ARM64 drivers, and export ISO images.
5. **Dedicated VI Vision-Assist Edition (`V4.0.4-VI`)**: Built with **NVDA screen reader**, default dark high-contrast mode, pure black wallpaper, inverted mouse cursor, and system audio cues. Filling an accessibility gap rarely addressed even across two decades of traditional x86 PE.
6. **Bilingual, Fast Boot & Full Transparency**: Instant Chinese/English language switching inside PE, streamlined startup scripts for fast boot, unique wallpaper per release for instant version identification, **unencrypted plaintext startup scripts inside the PE image**, and full MD5 / SHA1 / CRC32 checksums.

### Actively Maintained Editions

| Version | Windows Kernel | Build | x86 Emulation | x64 Emulation | Recommended Use |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **V0.0.4** | Windows 10 22H2 | `19045.3803` | Yes | No | Snapdragon 835 & older ARMv8.0 devices, 845, 850, 7c/8c, 8cx, SQ, Apple M VMs |
| **V1.5.3** | Windows 11 23H2 | `22631.2861` | Yes | Yes | Snapdragon 835–8cx, Microsoft SQ1–SQ3, Apple M VMs |
| **V3.0.4** | Windows 11 24H2 | `26100.1742` | Yes | Yes | Snapdragon X / X Plus / X Elite, 8cx, Microsoft SQ1–SQ3, Apple M VMs |
| **V4.0.4** | Windows 11 26H1 | `28000.1450` | Yes | Yes | **Required** for Snapdragon X2, NVIDIA DGX Spark (GB10), RTX Spark (N1X); recommended for X / 8cx / SQ / Apple M VMs |
| **V4.0.4-VI** | Windows 11 26H1 | `28000.1450` | Yes | Yes | **Vision-Assist Edition** for blind & visually impaired users (NVDA + high-contrast dark UI) |

### Community-Verified Hardware Compatibility (13 Platforms)

Every platform listed below has been verified through real-world testing by the BYDJ PE user community:

| CPU / Platform | V0.0.4 (`22H2`) | V1.5.3 (`23H2`) | V3.0.4 (`24H2`) | V4.0.4 / -VI (`26H1`) |
| :--- | :---: | :---: | :---: | :---: |
| **Apple M Series (VMs)** | Recommended | Recommended | Recommended | Recommended |
| **Snapdragon 835 (and earlier)** | Recommended | Recommended | Unsupported | Unsupported |
| **Snapdragon 845** | Recommended | Recommended | Supported | Supported |
| **Snapdragon 850** | Recommended | Recommended | Supported | Supported |
| **Snapdragon 7c / 7c Gen 2 / 7c+ Gen 3 / 8c** | Recommended | Recommended | Supported | Supported |
| **Snapdragon 8cx / Gen 2 / Gen 3** | Recommended | Recommended | Recommended | Recommended |
| **Microsoft SQ1 / SQ2 / SQ3** | Recommended | Recommended | Recommended | Recommended |
| **Snapdragon X / X Plus** | Unsupported | Unsupported | Recommended | Recommended |
| **Snapdragon X Elite** | Unsupported | Unsupported | Recommended | Recommended |
| **Snapdragon X2 Plus** | Unsupported | Unsupported | Unsupported | **Required** |
| **Snapdragon X2 Elite / X2 Elite Extreme** | Unsupported | Unsupported | Unsupported | **Required** |
| **NVIDIA DGX Spark (GB10)** | Unsupported | Unsupported | Unsupported | **Required** *(driver needed)* |
| **NVIDIA RTX Spark (N1X)** | Unsupported | Unsupported | Unsupported | **Required** *(driver needed)* |

> **Interactive CPU Picker & NVIDIA Driver Guide:** Use the interactive compatibility picker on the [official homepage](https://bydjpe.winos.me/en/#compatibility). For NVIDIA ARM64 systems, please inject the required device drivers first by following the [Driver Injection Guide](https://bydjpe.winos.me/en/drivers.html).

<details>
<summary><strong>More Screenshots (Vision-Assist Edition & NVIDIA DGX Spark Real Hardware)</strong></summary>

<br />

| V4.0.4-VI Vision-Assist Edition | NVIDIA DGX Spark (GB10) Real Hardware |
| :---: | :---: |
| <img src="https://bydjpe.winos.me/home/images/releases/v4-0-3-vi-1.png" alt="BYDJ PE V4.0.4-VI Vision-Assist Edition" width="440" /> | <img src="https://bydjpe.winos.me/home/NVIDIA/1.jpeg" alt="BYDJ PE running on NVIDIA DGX Spark GB10" width="440" /> |

</details>

### Downloads & Documentation

- **Download Mirrors (GitHub / Weiyun / OneDrive):** [bydjpe.winos.me/en/downloads.html](https://bydjpe.winos.me/en/downloads.html) | [GitHub Releases](https://github.com/bydjpe-support/BYDJPE/releases)
- **File Integrity Checksums (MD5 / SHA1 / CRC32):** [bydjpe.winos.me/en/checksums.html](https://bydjpe.winos.me/en/checksums.html)
- **Installer Guide (Local Boot / USB / ISO):** [bydjpe.winos.me/en/install.html](https://bydjpe.winos.me/en/install.html)
- **Driver Injection Guide (Dism++):** [bydjpe.winos.me/en/drivers.html](https://bydjpe.winos.me/en/drivers.html)
- **Wallpaper Version Identification:** [bydjpe.winos.me/en/wallpapers.html](https://bydjpe.winos.me/en/wallpapers.html)
- **Feb 2024 First-Edition Website Archive (V1.2):** [bydjpe.winos.me/legacy/](https://bydjpe.winos.me/legacy/)

### Why I Built BYDJ PE (Nov 2023 to Present)

When I started this project in November 2023, there was not a single genuinely usable ARM64 Windows PE anywhere on the internet. None had a working Start menu, a native File Explorer, or x86 and x64 emulation. Almost no maintenance tools could run, and it was deeply unfriendly to newcomers. I made up my mind to build an ARM PE with top-tier stability and capabilities that could rival or even surpass traditional x86 PE. Years later, we truly pulled it off.

On December 25, 2023, we registered our official [Coolapk account](https://www.coolapk.com/u/30784343) and posted the first teaser, followed by the first public release V1.0 on January 1, 2024. Since then the project has been continuously maintained across four parallel Windows 10 and 11 kernels. The hardest and most time-consuming hurdle was the early emulation work. At the time there was no AI to ask and no public research on extracting Windows x64 emulation out of a full OS into WinPE. I had to figure it out piece by piece until the entire x64 emulation module was extracted cleanly. From that moment on, BYDJ PE could run maintenance software just like a full Windows system.

Later, because real visually impaired users actually used BYDJ PE, their ideas and feedback inspired us to maintain the dedicated VI Vision-Assist Edition. Without them, that edition would not exist. I also want to give a heartfelt thank you to [Fengniao PE](https://pecmd.net/thread-664.htm): both our installer base and the very earliest source code of our website came from what he shared with me, which helped us tremendously.

BYDJ PE has always been driven purely by passion and goodwill: completely free, zero ads, no donations accepted, and all startup scripts inside the PE image remain unencrypted plain text. Thank you sincerely for using it, and if your friends use ARM Windows too, please remember to recommend it to them.

### Redistribution Policy & Contact

- **No unauthorized modified redistribution**: Please do not publicly redistribute modified builds without permission (private internal testing is fine). For authorization requests, contact `bydjpe.support@gmail.com`.
- **Attribution in public content**: If you feature BYDJ PE in videos, tutorials, or reviews, please clearly credit the name **BYDJ PE**.
- **Official Support Email**: `bydjpe.support@gmail.com`
- **Official Coolapk Profile**: [coolapk.com/u/30784343](https://www.coolapk.com/u/30784343)

---

<a id="简体中文"></a>

## 简体中文

**BYDJ PE**（原名 **CNBYDJ PE / 筑梦顶针**）是一款专为 **ARM64 Windows（Windows on ARM）** 设备打造的免费、无广告、非营利 **Windows PE（WinPE）** 系统维护环境。

项目立项于 **2023 年 11 月**，**2023 年 12 月 25 日**在酷安注册官方账号并发布首条预告，**2024 年 1 月 1 日**正式公开发布首个版本 V1.0 并持续维护至今。BYDJ PE 保留接近原版的系统体验与独立提取的完整 x86/x64 转译模块，同步维护 Windows 10/11 四套内核，并独立维护面向视障用户的 **VI 视障辅助版**。

### 核心特色

1. **四内核并行，13 类平台社区实测**：同步维护 Win10 22H2 与 Win11 23H2 / 24H2 / 26H1 四套内核；兼容性列表中的全部 13 类 ARM 平台均经热心用户社区真机实测验证，并非纸面兼容或仅限虚拟机。
2. **原生桌面与完整 x86 / x64 转译**：保留原生开始菜单、资源管理器与核心组件，Win11 内核支持独立提取的完整 x86 / x64 转译（Win10 仅支持 x86），日常维护体验与传统 x86 PE 几乎无异。
3. **注入驱动即享完整硬件与显示体验**：在安装器中加入对应驱动即可使用 **Wi-Fi、蓝牙、音频、电池电量显示与显卡驱动加载**，兼顾 **BitLocker** 与微软 **BlackLotus** 安全更新环境；当前维护的全部版本均支持**无驱动自动旋屏**，并集成 WinXShell 右键快捷调屏。
4. **全功能 PE 安装器**：自动识别系统语言，一站式完成写入本机 C 盘引导、制作或更新 U 盘 / 移动硬盘启动盘、修复开机启动项不显示、为 PE 注入驱动与导出 ISO 镜像。
5. **独立维护 VI 视障辅助版（`V4.0.4-VI`）**：内置 **NVDA 屏幕阅读软件**、默认暗黑模式、纯黑高对比壁纸、反转色鼠标指针与系统提示音。发展二十多年的传统 x86 PE 生态尚且鲜少顾及视障群体，我们先把这份空白在 ARM 平台上补齐。
6. **双语高效，一版一壁纸**：PE 内支持中文与英语双语切换并持续优化启动速度；每次更新均换专属壁纸方便识别版本，**PE 镜像内启动脚本全部保持未加密明文**，官网提供完整 MD5 / SHA1 / CRC32 校验值。

### 当前维护版本

| 版本 | Windows 内核 | 内部版本 | x86 转译 | x64 转译 | 适用平台建议 |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **V0.0.4** | Windows 10 22H2 | `19045.3803` | 支持 | 不支持 | 骁龙 835 及更早 ARMv8.0 设备、845、850、7c/8c、8cx、SQ、Apple M 虚拟机 |
| **V1.5.3** | Windows 11 23H2 | `22631.2861` | 支持 | 支持 | 骁龙 835～8cx、Microsoft SQ1～SQ3、Apple M 虚拟机 |
| **V3.0.4** | Windows 11 24H2 | `26100.1742` | 支持 | 支持 | 骁龙 X / X Plus / X Elite、8cx、Microsoft SQ1～SQ3、Apple M 虚拟机 |
| **V4.0.4** | Windows 11 26H1 | `28000.1450` | 支持 | 支持 | 骁龙 X2 系列、NVIDIA DGX Spark（GB10）、RTX Spark（N1X）**必选**；亦推荐骁龙 X / 8cx / SQ / Apple M 虚拟机 |
| **V4.0.4-VI** | Windows 11 26H1 | `28000.1450` | 支持 | 支持 | **视障辅助版**（内置 NVDA 读屏、纯黑高对比暗黑界面与系统提示音） |

### 社区全平台实测兼容性对照表（13 类平台）

| CPU / 平台 | V0.0.4 (`22H2`) | V1.5.3 (`23H2`) | V3.0.4 (`24H2`) | V4.0.4 / -VI (`26H1`) |
| :--- | :---: | :---: | :---: | :---: |
| **Apple M 系列（虚拟机）** | 推荐 | 推荐 | 推荐 | 推荐 |
| **骁龙 835（及更早设备）** | 推荐 | 推荐 | 不支持 | 不支持 |
| **骁龙 845** | 推荐 | 推荐 | 可用 | 可用 |
| **骁龙 850** | 推荐 | 推荐 | 可用 | 可用 |
| **骁龙 7c / 7c Gen 2 / 7c+ Gen 3 / 8c** | 推荐 | 推荐 | 可用 | 可用 |
| **骁龙 8cx / Gen 2 / Gen 3** | 推荐 | 推荐 | 推荐 | 推荐 |
| **Microsoft SQ1 / SQ2 / SQ3** | 推荐 | 推荐 | 推荐 | 推荐 |
| **骁龙 X / X Plus** | 不支持 | 不支持 | 推荐 | 推荐 |
| **骁龙 X Elite** | 不支持 | 不支持 | 推荐 | 推荐 |
| **骁龙 X2 Plus** | 不支持 | 不支持 | 不支持 | **必选** |
| **骁龙 X2 Elite / X2 Elite Extreme** | 不支持 | 不支持 | 不支持 | **必选** |
| **NVIDIA DGX Spark（GB10）** | 不支持 | 不支持 | 不支持 | **必选** *(需添加驱动)* |
| **NVIDIA RTX Spark（N1X）** | 不支持 | 不支持 | 不支持 | **必选** *(需添加驱动)* |

### 官网与实用导航

- **官方网站（含交互式 CPU 选型器）**：[bydjpe.winos.me](https://bydjpe.winos.me/)
- **官方下载页（GitHub / 微云 / OneDrive）**：[bydjpe.winos.me/home/downloads.html](https://bydjpe.winos.me/home/downloads.html) | [GitHub Releases](https://github.com/bydjpe-support/BYDJPE/releases)
- **文件完整性校验（MD5 / SHA1 / CRC32）**：[bydjpe.winos.me/home/checksums.html](https://bydjpe.winos.me/home/checksums.html)
- **安装到系统 / 制作启动盘教程**：[bydjpe.winos.me/home/install-to-system.html](https://bydjpe.winos.me/home/install-to-system.html)
- **为 BYDJ PE 添加驱动教程（Dism++）**：[bydjpe.winos.me/home/add-drivers.html](https://bydjpe.winos.me/home/add-drivers.html)
- **版本与壁纸识别图鉴**：[bydjpe.winos.me/home/wallpapers.html](https://bydjpe.winos.me/home/wallpapers.html)
- **2024 年 2 月初版官网历史留档（V1.2）**：[bydjpe.winos.me/legacy/](https://bydjpe.winos.me/legacy/)

### 为什么做 BYDJ PE（2023 年 11 月至今）

2023 年 11 月立项之初，全球互联网都还找不到一个真正好用的 ARM64 Windows PE。没有正常的开始菜单，没有原生的资源管理器，更没有 x86 与 x64 转译，能跑的维护软件寥寥无几，对新手非常不友好。当时我下定决心，要做就做一个稳定性最好、功能甚至超越传统 x86 PE 的 ARM PE。这几年下来，这件事我们真的做到了。

2023 年 12 月 25 日我们在[酷安](https://www.coolapk.com/u/30784343)注册官方账号并发布了首条预告，2024 年 1 月 1 日正式公开发布首个版本 V1.0，并持续维护至今，同步更新 Windows 10 / 11 四套内核。这几年里最耗时、也最难啃的骨头就是最初的转译适配。当时既没有 AI 可以问，也没有人研究怎么把这套转译功能从正常的 Windows 系统中提取出来放到 PE 里，只能自己一点点摸索，最终完整提取出了整套 x64 转译模块。从那一刻起，BYDJ PE 终于能像正常 Windows 系统一样流畅运行各类维护软件。

后来，因为真实用户里真的有视障朋友，在他的想法与启发下，我们专门维护起了 VI 视障辅助版。如果没有他，这个版本就不会存在。在这里也要特别感谢[蜂鸟 PE](https://pecmd.net/thread-664.htm)，无论是我们的安装器，还是这个网站最早的源码，最初都是用的他给我的东西，帮了我们很大的忙。

BYDJ PE 始终源于纯粹的兴趣与良心：免费、零广告、不接受捐赠，PE 镜像内的启动脚本也全部保持未加密明文。非常感谢您的使用，如果身边的朋友也在用 ARM Windows，请记得向他推荐。

### 使用须知与联系反馈

- **二次修改与分发**：禁止未经许可公开发布二次修改版本（仅限个人内部测试除外）；如需授权请联系 `bydjpe.support@gmail.com`。
- **公开内容署名**：若使用 BYDJ PE 制作视频、教程或测评，请明确标注本 PE 名称「**BYDJ PE**」。
- **反馈邮箱**：`bydjpe.support@gmail.com`
- **官方酷安主页**：[coolapk.com/u/30784343](https://www.coolapk.com/u/30784343)
