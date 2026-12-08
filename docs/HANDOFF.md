# HANDOFF — 到点下班 / ShutdownTimer

> 生成时间：2026-12-08 17:30（Asia/Shanghai），由 Qoder Desktop 会话 `e4f03125` 导出。
> 本文只写**当场复核过的事实**（命令输出 / 文件哈希 / 线上状态）。凡没实测的，明确标「未验证」。
> 接手方：DeepSeek Harness（本机 `D:\DeepSeek Harness`，配置目录 `C:\Users\Administrator\.claude`）。
> 配套：仓库根 [AGENTS.md](../AGENTS.md)（红线与发布顺序）、[docs/agent-memory.md](agent-memory.md)（委托人的表达与验收口径）。

---

## 0. 冷启动三步

1. 读 `AGENTS.md`，尤其「红线」那一节——第一条是测试永远不许真关机。
2. 跑 `python selfcheck.py`，退出码 0 说明你手上的源码和产物是同一份。
3. 从第 5 节的待办里挑一条开始，不要自己另起需求。

---

## 1. 这个产品的使命

给普通人在自己电脑上装的一个「设好时间，到点就关」的小工具。它的存在理由只有三条，任何新功能都要能落到其中一条上，否则不做：

1. **到点必须真的关**——锁屏、睡眠、待机都得准时（这是 v1.0.4 的核心，用系统可唤醒定时器 + 独立兜底线程做到）。
2. **关窗前给人一次反悔机会**——最后 60 秒右下角提醒，一键取消（`WARN_SECONDS = 60`）。
3. **不打扰**——免安装单文件、关窗进托盘常驻、无账号无上传无埋点。

非目标（委托人明确拒绝过，别自作聪明加）：不做云服务、不做多设备同步、不做统计上报、不商用（许可证 CC BY-NC 4.0，只改主仓库 README + LICENSE，GitHub 头部显示 Other 是预期）。

---

## 2. 当前状态（2026-12-08 复核）

| 项 | 值 | 怎么确认的 |
|:---|:---|:---|
| 版本 | v1.0.4（`CURRENT_VERSION = "1.0.4"`） | 读 `ShutdownTimer.py` |
| 清单发布日期 | 2026-11-05 | `version.json` |
| 站点 | https://shutdown.828696.xyz （仓库根 `CNAME`，Pages 经典分支构建） | 线上下载并比对哈希 |
| Release | https://github.com/ZSOF-Rui/ShutdownTimer/releases/tag/v1.0.4 | 清单里的 `release_url` |
| 主仓库最后三提交 | `c7bdf53` 文档不再触发重编 / `dfa1598` 英文 README / `82409a5` v1.0.4 产物与清单 | `git log` |
| 工作树 | 两个仓库均干净，无未推送提交 | `git status` |
| 英文文档 | `README_en.md` 已上线，README 第 3 行有中英互切 | 本会话推送后线上核对 |

四个产物的实际哈希（`sha256`，均已与清单逐一比对通过）：

| 文件 | 字节 | sha256 |
|:---|---:|:---|
| `ShutdownTimer.exe` | 14,764,544 | `60142d005dbab39244b919b4cbaf5446c2c176dac717fad4ff0c98213896483b` |
| `ShutdownTimer_x86.exe` | 9,435,136 | `da99fb6940fb95efcea4a56a6f4a73ac919eb14a70e53d1f5da56cbb7d753ff1` |
| `ShutdownTimer-macos-arm64.dmg` | 22,895,869 | `a992d21ab1a8a95d66a630317054a87c474e82bf12fa7099b40d189979db9903` |
| `ShutdownTimer-macos-x64.dmg` | 25,421,109 | `2816f688a8d0f856c8bf785f713e308d2c1774ede46718a87b5d62d8c7627737` |

需求口径（对外文案必须与代码/站点一致，别改数）：`WARN_SECONDS = 60`；预设 5 分 / 10 分 / 30 分 / 1 小时；`UNITS = ("second", "minute", "hour")`；系统要求 Windows 7 SP1+（x86）/ Windows 10+（x64）/ macOS 12+。

---

## 3. 两个仓库怎么分工

| 仓库 | 本地路径 | 作用 |
|:---|:---|:---|
| `ZSOF-Rui/ShutdownTimer` | `F:\Program\GitHub\ShutdownTimer\ShutdownTimer` | **站点 + 分发 + 发布构建**。官网 `index.html`、`changelog/`、四产物、五份清单、以及 `ShutdownTimer.py` 本体都在这。`build.yml` 在这里自编四产物并自动替换回本仓库。 |
| `ZSOF-Rui/ShutdownTimer-Mac` | `F:\Program\GitHub\ShutdownTimer\ShutdownTimer-Mac` | **Mac 移植血统仓库**。保留 Mac 专属改动与旧版 `build-all.yml`（四目标矩阵），`HANDOFF.md`（2026-10-20 那份 v1.0.4 迭代记录）在这里。 |

发布只走站点仓库的 `build.yml`。Mac 仓库不再负责出包，它记的是源码演进史。

版本号一致性由 workflow 校验：标签触发时 `tag == v<CURRENT_VERSION>`，对不上直接停，不会编出「标签 v1.0.5、清单写 1.0.4」的东西。

---

## 4. 验收命令（每次发版逐条跑，别凭 CI 绿灯收工）

```bash
# 1) 清单与实际产物一致
python - <<'PY'
import hashlib,json
pairs=[('version.json','ShutdownTimer.exe'),('version-x86.json','ShutdownTimer_x86.exe'),
       ('version-macos-arm64.json','ShutdownTimer-macos-arm64.dmg'),
       ('version-macos-x64.json','ShutdownTimer-macos-x64.dmg'),
       ('update/version.json','ShutdownTimer.exe')]
for m,f in pairs:
    d=json.load(open(m,encoding='utf-8')); real=hashlib.sha256(open(f,'rb').read()).hexdigest()
    print(m,f,d.get('version'),d.get('sha256')==real)
PY

# 2) 架构对得上：x64 PE 机器数 0x8664，x86 是 0x014C，dmg 里能扫到 Mach-O cpu type 'koly'(arm64)
python - <<'PY'
import struct
for f,exp in [('ShutdownTimer.exe',0x8664),('ShutdownTimer_x86.exe',0x014C)]:
    b=open(f,'rb').read(); pe=struct.unpack_from('<I',b,0x3c)[0]
    print(f,hex(struct.unpack_from('<H',b,pe+4)[0]),struct.unpack_from('<H',b,pe+4)[0]==exp)
PY

# 3) 线上产物与仓库一致（代理在本机 7890）
curl -x http://127.0.0.1:7890 -sL -o /tmp/p.exe https://shutdown.828696.xyz/ShutdownTimer.exe
sha256sum /tmp/p.exe

# 4) 自检（绝不真关机）
python selfcheck.py
```

第 1 步现在五个全 `True`。任何一步假了，就不要把版本对外说「已发布」。

---

## 5. 待办（按优先级，都是委托人知道的事）

1. **社交分享缩略图 `assets/og-image.png`（1200×630）** —— `index.html` 里 `og:image` 那一行还注释着，没图就不生效。做法：拿 `F:\AI-APP\ShutdownTimer\poster\src\poster.html` 的配色与版式重排成 1200×630，别直接把竖版海报裁切。用 headless Edge 出图：
   ```bash
   "/c/Program Files (x86)/Microsoft/Edge/Application/msedge.exe" --headless=new --disable-gpu \
     --no-first-run --hide-scrollbars --force-device-scale-factor=2 --window-size=1200,630 \
     --user-data-dir="F:\AI-APP\ShutdownTimer\.tmp\edge-pp" \
     --screenshot="F:\AI-APP\ShutdownTimer\.tmp\og.png" "file:///F:/.../og.html"
   ```
   机器上没有 Chrome Stable，Edge 是唯一可用的无头渲染器。
2. **宣传海报已交付但未进仓库** —— 成品 `F:\AI-APP\ShutdownTimer\poster\shutdown-timer-v1.0.4-poster.png`（3200×4600，sha256 `f045d8b5349d9efbc1cf3e35a264a8d0b6790c80ce893d2a5a96ca6d2cebd180`），源文件 `poster/src/poster.html` + 素材。要不要提交进 `docs/` 由委托人决定，他没点头之前先别塞。
3. **Mac 仓库里的历史包袱** —— 13 个 `ShutdownTimer_v1.0.4_backup_*.py` 有 9 个已被 git 跟踪（2026-10-20 那批），另有 4 个 2026-11-04 的未跟踪备份和一个未跟踪 `selfcheck.py`。清理属于破坏性操作，**要委托人明确点头才能删**，别顺手 `git rm`。
4. **v1.0.5 候选（委托人提过方向，未排期）** —— Mac 端托盘/菜单栏常驻与 Windows 端对齐；自动更新在 macOS 上的路径已经写在代码里（`_apply_update_macos()`），但真机验证状态未记录。

---

## 6. 已知坑（都是踩过的，别再踩）

- **`id: read` 缺了会把空版本号推上线。** `version` job 的 `outputs` 引的是 `steps.read.outputs.app_version`，那一步没有 `id` 时取到空字符串，清单就成了 `"version": ""`。现在 workflow 里 `publish` 第一步有非空断言，两者都不能删。
- **`paths-ignore` 是「全命中才跳过」。** 只要本次改动里有一个文件不在排除列表，四平台就重编一轮。带 `[skip ci]` 最稳。
- **`GITHUB_TOKEN` 的自动提交不会生成可见 workflow run**，但会触发 `pages build and deployment` 刷新站点。判断发布是否生效去看线上文件哈希，别看 Actions 列表。
- **Python `urllib` 走本机代理会随机 `SSL: UNEXPECTED_EOF_WHILE_READING`**，`curl -x` 同 URL 正常。轮询 GitHub API 用 curl 子进程，别用 urllib 重试硬扛。
- **取消 workflow run**：`POST /actions/runs/{id}/cancel` 返回 202，状态要再读一次才作数；`workflow_dispatch` 的 body 必须是 `{"ref":"main"}`。
- **Git Bash 里 `shutdown` 的参数会被路径转换吃掉**（`/s` 变盘符），必须先 `export MSYS2_ARG_CONV_EXCL='*'`；`shutdown /a` 返回 1116 是「当前没有排程关机」，不是失败。
- **截图/DPI**：1600px 宽的海报正文 ≥18px、标题 ≥26px；界面截图要在高 DPI 实机看最右侧有没有被裁。

---

## 7. 本机能力清单（dsh 环境里没有这些东西）

这台机器的 Qoder Desktop 装了 42 个用户级 Skill、9 个插件、若干 MCP server 和 2 个自定义 agent。**DeepSeek Harness 用不到它们**，所以凡在原环境靠这些能力完成的事，这里给的是可复制的命令或文件路径，全量清单在 `D:\QoderHandoff\qoder-capabilities.md`。

对本项目真正有用的替代做法：

| 原来靠 | 现在怎么办 |
|:---|:---|
| Chrome DevTools MCP 截图 | headless Edge（见第 5 节第 1 条） |
| 代理访问 GitHub API | `git credential fill` 取 token + `curl -x http://127.0.0.1:7890` |
| 海报/宣传图排版 | `F:\AI-APP\ShutdownTimer\poster\src\poster.html` 手改网格，像素扫描验裁切 |
| 关机排程验证 | 只读 `Get-WinEvent` 的 User32 1074 事件，不要用 `shutdown /a` 去「探」（会把排程取消掉） |

委托人机器上的其他在办项目（各自独立仓库，别混）：`F:\Program\HF-Metro`、`F:\Program\4399`、`F:\Program\SuperReader`、`F:\AI-APP\HSBus`、`F:\Program\1000W`、`F:\Program\StarProgram`。
