# 高频 UI 测试工具实测与复盘（`gameview.py` 直连 hdc）

> 归档说明：本文是 **2026-12-27** 的实测/复盘记录，**非现行规则**。现行工具用法见主仓 `Harmomeow-Craft-Launcher/tools/devecocli/README.md` 与 [`设备操作测试指南.md`](../../../00-current/设备操作测试指南.md)；本文解释「为什么这样做」并保留耗时数据。
> 原始证据（工作区根）：`stuffs/research/forge-neoforge-addons/evidence/30-shader-world-demo-timing.md`、`32-fast-tools-benchmark.md`、`33-shader-pack-matrix-2641-vulkan.md` 及对应脚本/JSON/截图。

## 1. 背景与问题

- 日常随机调试（看画面→点/按→再看→看日志）的高频原语之前都走 `devecocli` CLI：每次调用有 Node CLI/设备发现/进度条开销；带 `--window` 的输入还要查 WMS；截图走 `snapshot_display + ls + file recv + 临时目录 + 校验 + rm`；日志走 `hilog` 流式收集。
- 旧 `gameview.py shot` 每张重跑 `window list + layout + 截图 + cv2`，单张 10–12s；一个「截图→点→再截图→看日志」小循环 35s+。
- 用户同时指出收尾「滚到底部复位」是无关动作，要求取消。

## 2. 改动要点（直连 hdc 的 `gameview.py`）

- 热路径直接调用 `hdc` 原语：`hidumper -s WindowManagerService -a -a`、`uitest dumpLayout`、`snapshot_display`、`uitest uiInput {click,keyEvent,swipe,fling}`、`hilog -x`、本地 `latest.log`。
- `game-xc` 缓存：按「窗口 id + WMS 窗口 bounds」失效；`--refresh-xc` 强制刷新；`--format jpeg`、`--no-buttons`、`--full`、`--xc`；`layout --window` 在 `-w` 空树时回退整屏 dump 按 `hostWindowId` 过滤。
- 工具集子命令：`shot / windows / layout / click / key / swipe / fling / log`；`click --id` 走 layout 取中心；PIL/cv2 懒加载。
- 收尾：只恢复改过的配置；不再做滚动复位；清场实测约 1.6s（不滚底）。

## 3. 实测数据

### 3.1 原语对比（display 0 / 3296×2472；游戏 1280×664）

| 原语 | 旧 | 新 |
|---|---|---|
| 窗口列表 | `devecocli window list` 1.4–2.4s | 直读 WMS 0.15–0.25s（`gameview.py windows` 含启动 0.25–0.77s） |
| 布局 / game-xc | `devecocli layout` 2.5–2.9s | `uitest dumpLayout` 0.85–1.05 + recv 0.15s；CLI ~1.5s；缓存后 0 |
| 全屏截图 | `devecocli screenshot` 1.2–3.3s；游戏中 3.2–7.8s | PNG 0.9–1.2s + recv 0.14–0.20s；JPEG 0.57–0.59s + recv 0.15–0.21s |
| 截图+按钮 | 旧 `gameview.py shot` 10–12s/张（3 张 32.4s） | 首张（含 layout）4.4–4.6s；缓存后 JPEG+按钮 2.6s（墙钟 3.6s）；JPEG 无按钮 1.2s（墙钟 2.1s）；PNG 无按钮 2.4s（墙钟 3.4s） |
| 点击 | `devecocli click` 2.0–3.3s（均 2.15s） | 直发 `uitest uiInput click` 0.34–0.40s；CLI 0.8–1.1s（`--window` 另加 ~0.25s WMS） |
| 滑动 | `devecocli swipe` ~4.0s | CLI ~0.95s |
| 日志 | `devecocli log` 1.8–3.0s/次（12 次 35.5s） | 本地 `latest.log` ~0.001s；hilog 直读 0.13–0.14s |
| 按钮分析 | 旧每次 top-level import cv2 0.85–0.94s，检测 0.04–0.06s | 懒加载；`--no-buttons` 不付；加按钮仍 ~0.65–0.9s |

### 3.2 光影验收演示（30 号证据，两轮）

- 基线 `shader_demo_timing.py`：总数 134.51s；核心测试 94.58s（`gameview` 3 张 32.39s、`devecocli log` 12 次 35.49s、swipe 7 次 27.80s、click 5 次 10.75s）；收尾 36.81s（5×swipe 滚底 ~20s）。
- 优化版 `shader_fast_demo.py`：总数 78.26s（核心 65.78s、收尾 10.48s）；完整滚底复位另计 +22.08s = 100.34s。手段：本地日志尾随、缓存 `game-xc` + 直接截图裁剪、固定坐标、去掉多余 swipe、收尾不滚底。
- 游戏启动本身波动大（26.4.1 + Iris/BSL 的 JVM→登录约 48–57s），夹具收益以命令统计对比为准。

### 3.3 通用工作流实机（32 号证据）

用新工具跑「切测试设置→启动 26.4.1→标题→世界→4 张世界图→`shot→Enter→shot→Back→shot→log` 调试循环→直点/直滑→清场（不滚底）」，合计 **56.3s**（含游戏启动/加载与 4 张图；清场 1.55s）。世界截图为 5–10s 后稳定；JPEG 无按钮 2.1s、JPEG+按钮 3.6s、PNG 无按钮 3.4s；首张刚进世界 PNG+按钮 11.19s（光影编译拖慢，不优于旧 10.3s）。`Enter(2054)` 本次未见聊天栏；`Back` 打开暂停菜单；直点链路已由进世界流程验证。

## 4. 踩坑记录

- `devecocli ui screenshot` **不覆盖已存在文件，失败仍 rc=0**（只打印 `Error: Screenshot file already exists`）。优化脚本早期复用旧 `title-full.png`，导致标题检测读到旧红底图/失败；后改为唯一文件名/先删旧文件并校验 `Screenshot saved` + 文件存在。
- `uitest dumpLayout -w` 对非焦点窗口可能返回空树（420B）；需回退整屏 dump 按 `hostWindowId` 过滤。
- 26.4.x 标题在日志就绪后仍有淡入；按钮半透明时候选检测为 0；需等候选出现/重截。
- 刚进世界光影首帧编译时 PNG 截图/编解码很慢；日常应 JPEG 或先等 2–3s。
- `snapshot_display` 存 PNG 需 `-t png`，不带 `-t` 只接受 `.jpeg`。
- 游戏窗口崩溃/关闭后 `aa force-stop` 会连启动器一起停；收尾需按是否只剩启动器处理。

## 5. 结论与后续

- 直连 hdc + 缓存 + 懒加载对高频原语有数量级收益；工具用法已留在主仓 README 与测试指南，本文只保留数据与过程。
- 进一步可做：常驻 helper（摊掉 Python 启动 ~0.4s 与 cv2 ~0.9s）、纯 PIL 轻量按钮检测、一次启动内多项检查代替反复冷启动；光影回归的 26.4.1 启动耗时为最大项（见 `26.4.1-Vulkan-Iris光影包-实测.md`）。
