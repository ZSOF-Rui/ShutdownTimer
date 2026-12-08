# ShutdownTimer

🌏 **中文** | [English](README_en.md)

> ⏰ A beautiful cross-platform shutdown timer with custom wallpapers, themes, autostart, auto-update and lock-screen reliable triggering

> 一款精美的跨平台定时关机工具，让电脑在指定时间优雅地自动关闭。

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-blue)
![Python](https://img.shields.io/badge/python-3.8%2B-blue)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey)](https://creativecommons.org/licenses/by-nc/4.0/deed.zh)
![Version](https://img.shields.io/badge/version-1.0.4-orange)

---

## ✨ 特性

- 🎨 **精美界面** — 圆角卡片式设计，平滑动画，支持深色/浅色模式
- 🖼️ **自定义壁纸** — 本地图片 / 网络链接 / 随机图源（Picsum、LoremFlickr、二次元、Bing）
- 🌈 **四种主题** — 午夜蓝 / 暗夜紫 / 森林绿 / 落日橙，切换跟手、无需重启
- 🌏 **中英双语** — 一键切换，丝滑过渡
- ⏱️ **三种单位** — 秒 / 分钟 / 小时，外加 5 分 / 10 分 / 30 分 / 1 小时快捷预设
- 🗓️ **定时关机** — 指定时刻只关一次，或按星期日循环（周一到周五 23:30 之类）
- 🔔 **关机前提醒** — 最后 60 秒右下角浮层，一键取消
- 📋 **定时日志** — 记下每次设定与触发，「到点没关」能回看原因
- 🔒 **锁屏可靠** — 交给内核可唤醒定时器，锁屏、睡眠、待机都能准时触发
- 🖱️ **托盘常驻** — 关窗口不退出程序，日循环需要它一直在
- 🚀 **开机自启** — 一键开关，注册表 / LaunchAgents 自动处理
- 🔄 **自动更新** — 检测新版本，一键下载替换重启
- 💾 **配置持久化** — 主题、语言、壁纸、定时规则全部记住

---

## 📸 截图

以下都是 v1.0.4 实机截图（浅色模式 · 午夜蓝主题）。

| 主界面 | 倒计时进行中 |
|:---:|:---:|
| ![主界面](docs/screenshot-main.png)<br>秒 / 分钟 / 小时三种单位与快捷预设 | ![倒计时](docs/screenshot-countdown.png)<br>圆环进度 + 具体关机时刻，按钮换成「取消定时」 |

| 设置面板 | 定时关机 |
|:---:|:---:|
| ![设置面板](docs/screenshot-settings.png)<br>语言、四种主题、壁纸、自启、更新检查、定时日志入口 | ![定时关机](docs/screenshot-schedule.png)<br>指定时刻 / 日循环两个分段，星期可单选多选 |

| 关机前提醒 | 定时关机日志 |
|:---:|:---:|
| ![关机前提醒](docs/screenshot-reminder.png)<br>最后 60 秒右下角浮层，可直接取消关机 | ![定时日志](docs/screenshot-log.png)<br>每一次设定与触发都留了一行 |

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

需要 Python 3.8 及以上（Windows 7 / 32 位产物用的就是 3.8），唯一第三方依赖是 Pillow。

仓库根目录的三份文件就是发布产物的全部输入：

| 文件 | 作用 |
|:---|:---|
| [`ShutdownTimer.py`](ShutdownTimer.py) | 全部源码，单文件，四个平台共用同一份 |
| [`app.ico`](app.ico) | 程序图标，Windows 打包直接引用，macOS 由它现出 `.icns` |
| [`selfcheck.py`](selfcheck.py) | 自检脚本，`python selfcheck.py` 无人值守跑一遍关键路径 |

> `selfcheck.py` 里的关机调用被替换成了空函数，跑它不会真的关机。

> 需要商用（集成进付费产品、对外提供收费服务等）请先联系版权人取得书面授权，见下方「许可协议」。

### 自己构建

仓库自带 [.github/workflows/build.yml](.github/workflows/build.yml)：改一次
`ShutdownTimer.py` 推上来（或打一个 `v*` 标签），Actions 就用同一份源码编出
上面四个产物，编完自动把仓库里对应的 `exe` / `dmg` 和四份 `version*.json`
换成新版本，Pages 跟着刷新，不用手动传文件。

- 版本号只认代码里的 `CURRENT_VERSION`；用标签触发时会再核对
  `tag == v<CURRENT_VERSION>`，对不上直接停，避免编出「标签 1.0.5、清单 1.0.4」
- 更新提示文案在根目录 [`release-notes.json`](release-notes.json)，改文案不用动 workflow
- 自动提交的信息带 `[skip ci]`，且 workflow 的 `paths-ignore` 排除了所有产物与清单，
  不会自己把自己再触发一遍
- 同一个 `paths-ignore` 也排除了 README / `docs/` 截图 / changelog / 网页这些纯文档，
  改文案不会白烧一轮四平台重编
- 某一条腿没编出来（比如 macOS runner 一时抢不到机器）时，另外三条照样替换，
  日志里会写明缺了哪个
- 接手维护请先读仓库根目录的 [`AGENTS.md`](AGENTS.md)（红线与发布顺序）和
  [`docs/HANDOFF.md`](docs/HANDOFF.md)（当前状态、验收命令、待办）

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
