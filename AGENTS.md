# AGENTS.md — 到点下班 / ShutdownTimer

给接手本仓库的编码 agent 的操作规程（Qoder、DeepSeek Harness、Claude Code 一律适用）。
项目当前状态与待办见 [docs/HANDOFF.md](docs/HANDOFF.md)，委托人的表达口径见 [docs/agent-memory.md](docs/agent-memory.md)。

## 这是什么

单文件 Tkinter 定时关机工具，Windows（含 Win7 / 32 位）+ macOS 双平台。中文品牌名「到点下班」，仓库与二进制名 `ShutdownTimer`。
唯一源码是根目录 `ShutdownTimer.py`，**版本号唯一来源是其中的 `CURRENT_VERSION`**，其他地方的版本号都由 CI 派生。

## 红线（违反即返工）

1. **任何测试、自检、演示、截图都不允许真的关机。** `selfcheck.py` 的做法是把 `ShutdownApp._do_shutdown` / `_do_shutdown_mac` 替换成空函数；新增任何会走到触发路径的代码，都要沿用同样的替换，不能图省事调 `shutdown`。
2. **不许 force push。** 委托人会直接用 GitHub 网页端 / 桌面端改仓库，推之前先 `git fetch`，把远端提交 rebase 进来再推。
3. **token 不落地。** GitHub 凭据用 `git credential fill` 现场取，绝不打印、绝不写进文件或提交。
4. **临时产物不进仓库根目录，也不进 C 盘。** Nuitka 的 `*.build/`、`*.onefile-build/`、`dist/`、截图草稿一律放本机 `F:\AI-APP\ShutdownTimer\.tmp\`。
5. **不造假证据。** 说「验证通过」必须是真的跑过：真机截图、真产物、真哈希。UI 没在真机看过就明确说没看过。

## 改完怎么验

```bash
python selfcheck.py          # 退出码 0 才算过；它会跑主窗口→2 秒倒计时→定时对话框→日志窗口
```

改界面还要真的把程序跑起来看效果（浅色高 DPI 下截图检查有没有裁切），类型和逻辑过了不等于功能过了。

## 发布一个版本（顺序固定，别跳步）

1. 改 `ShutdownTimer.py`：功能 + `CURRENT_VERSION`。
2. 写 `release-notes.json` 四段文案（`windows-x64` / `windows-x86` / `macos-arm64` / `macos-x64`，每段 `notes` 中文、`notes_en` 英文）。改文案不用动 workflow。
3. 提交推 `main`（或打 `v<版本>` 标签）→ `.github/workflows/build.yml` 自动编四个产物。
4. 该 workflow 自己把产物与清单换回 `main`（提交信息带 `[skip ci]`）：
   `ShutdownTimer.exe` / `ShutdownTimer_x86.exe` / `ShutdownTimer-macos-arm64.dmg` / `ShutdownTimer-macos-x64.dmg`
   + `version.json` / `version-x86.json` / `version-macos-arm64.json` / `version-macos-x64.json` / `update/version.json`
   + 根目录 `ShutdownTimer.py`、`app.ico`、`selfcheck.py`、`docs/screenshot-*.png`。
5. 验收要逐条实测，CI 绿灯不算完（命令见 docs/HANDOFF.md 第 4 节）。
6. Release：给标签传同名资产。

## 纯文档改动

`build.yml` 的 `paths-ignore` 只有在**本次改动的每个文件都命中排除规则**时才跳过构建，漏一个就会白烧一轮四平台重编。所以改 README / 网页 / 文档一律在提交信息里带 `[skip ci]`。

## 已知坑

- **version job 里 `从源码读 CURRENT_VERSION` 那一步的 `id: read` 不能删。** 删了 `${{ steps.read.outputs.app_version }}` 会静默变空，上一版就是这么把 `"version": ""` 的清单推上线的。`publish` 第一步的空值断言是兜底，两者都要在。
- **Nuitka 重建不是字节可复现的。** 同一版本重编 sha256 会变，别拿旧哈希当新构建的基线。
- **macOS arm64 runner 经常排队或缺货**，换标签不一定有用；job 状态会撒谎，以仓库里出现的产物和源码 blob 为准。
- **Pages 走的是经典分支构建**，`GITHUB_TOKEN` 的自动提交不会新建可见的 workflow run，但会触发 `pages build and deployment` 刷新站点——没看到 run 不等于没生效，去线上验。
