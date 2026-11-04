# ShutdownTimer

> ⏰ A beautiful cross-platform shutdown timer with custom wallpapers, themes, autostart, auto-update and lock-screen reliable triggering

> 一款精美的跨平台定时关机工具，让电脑在指定时间优雅地自动关闭。

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-blue)
![Python](https://img.shields.io/badge/python-3.9%2B-blue)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey)](https://creativecommons.org/licenses/by-nc/4.0/deed.zh)
![Version](https://img.shields.io/badge/version-1.0.4-orange)

---

## ✨ 特性

- 🎨 **精美界面** — 圆角卡片式设计，平滑动画，支持深色/浅色模式
- 🖼️ **自定义壁纸** — 本地图片 / 网络链接 / 随机图源（Picsum、LoremFlickr、二次元、Bing）
- 🌈 **四种主题** — 午夜蓝 / 暗夜紫 / 森林绿 / 落日橙
- 🌏 **中英双语** — 一键切换，丝滑过渡
- ⚡ **快速预设** — 5分钟 / 10分钟 / 30分钟 / 1小时
- 🔒 **锁屏可靠** — 后台线程 + wall clock，锁屏后仍能准时触发
- 🚀 **开机自启** — 一键开关，注册表 / LaunchAgents 自动处理
- 🔄 **自动更新** — 检测新版本，一键下载替换重启
- 💾 **配置持久化** — 主题、语言、壁纸全部记住

---

## 📸 截图

| 主界面 | 设置面板 |
|:---:|:---:|
| ![main](docs/screenshot-main.png) | ![settings](docs/screenshot-settings.png) |

---

## 🚀 快速开始

### 下载使用

前往 [Releases](../../releases) 下载最新版本：

- **Windows 10 / 11（64 位）**：`ShutdownTimer.exe`（双击即用，无需安装）
- **Windows 7 SP1 及以上 / 32 位**：`ShutdownTimer_x86.exe`（老机器与 Win7 选这个）
- **macOS Apple 芯片（arm64）**：`ShutdownTimer-macos-arm64.dmg`
- **macOS Intel（x64）**：`ShutdownTimer-macos-x64.dmg`（挂载后把 app 拖进 Applications）

> 两个 Windows 版本功能完全一致，只是打包架构不同：x64 版性能更好，x86 版兼容 32 位系统与 Windows 7。

### 从源码运行

本作品以 CC BY-NC 4.0 授权，你可以自由克隆、阅读、修改并在本地运行（限非商业用途）：

```bash
git clone https://github.com/ZSOF-Rui/ShutdownTimer.git
cd ShutdownTimer
pip install Pillow
python ShutdownTimer.py
```

> 需要商用（集成进付费产品、对外提供收费服务等）请先联系版权人取得书面授权，见下方「许可协议」。

---

# 许可协议 / License

**SPDX-License-Identifier:** `CC-BY-NC-4.0`
（GitHub 的许可证索引不含 NC 系列，仓库头部会显示 “Other”，不影响授权效力）

<a href="https://creativecommons.org/licenses/by-nc/4.0/deed.zh">
  <img src="https://licensebuttons.net/l/by-nc/4.0/88x31.png" alt="CC BY-NC 4.0" align="left" hspace="10">
</a>

**ShutdownTimer** 的源代码、文档、图像与图标等作品，采用
[知识共享 署名-非商业性使用 4.0 国际许可协议（CC BY-NC 4.0）](https://creativecommons.org/licenses/by-nc/4.0/deed.zh) 授权。
完整法务文本见仓库根目录的 [LICENSE](LICENSE)。

Copyright (c) 2026 ZSOF.Rui

<br clear="all">

## 你可以

在遵守本协议的前提下，自由地：

- **共享** — 在任何媒介以任何形式复制、再传播本作品；
- **演绎** — 修改、转换或以本作品为基础进行创作，并分发你的版本；
- 用于**个人、学习、研究等非商业目的**，无需另行申请许可。

## 你必须

- **署名（BY）** — 给出合理的署名，提供指向本许可协议的链接，并说明你是否修改了原作品；
  不得以任何方式暗示版权人为你的使用背书。
- **非商业性使用（NC）** — 不得将本作品用于主要追求商业利益或货币报酬的用途
  （包括但不限于集成到商业产品、提供付费服务、用于盈利性经营活动）。

## 你不可以

- 移除、篡改或隐藏本作品中的版权声明、作者署名或许可条款；
- 对本作品施加法律条款或技术措施，限制他人获得本协议授予的自由；
- 用于商业目的——如需商用，请先取得书面授权（见下）。

> 反向工程、反编译仅在法律明确允许的范围内（如互操作性）才被容许。

## 商用与例外授权

超出 CC BY-NC 4.0 授权范围的使用（商业发行、付费服务、免除署名等），
请通过以下方式联系版权人获取书面授权：

- 邮箱：xinchencloud@outlook.com
- GitHub：https://github.com/ZSOF-Rui

## 免责声明

本作品按「现状」提供，版权人不提供任何明示或暗示的保证，包括但不限于适销性、
特定用途适用性和非侵权性保证。在任何情况下，版权人均不对因使用或无法使用本作品
而产生的任何直接、间接、偶然、特殊或后果性损害承担责任。

---

**License: Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**
Copyright (c) 2026 ZSOF.Rui

You are free to share and adapt this work for **non-commercial** purposes only,
as long as you give appropriate credit, indicate the changes you made, and
provide a link to the license. Commercial use requires prior written permission
from the copyright holder. See [LICENSE](LICENSE) for the full legal code.

中文段落是对 CC BY-NC 4.0 的非官方摘要；如有出入，以
[LICENSE](LICENSE) 中的英文法务原文为准。

---
