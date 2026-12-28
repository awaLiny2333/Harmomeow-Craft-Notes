# Harmomeow Craft Notes

> **Harmomeow Craft Launcher** 的工程笔记：在鸿蒙 PC（2in1）上**原生运行 Minecraft Java 版**的启动器。
> 这里只记录**当前确定的事实、契约与机制**；设计/取证/复盘过程在 `90-archive/`。**不含源码** —— 启动器代码在另一个仓库 `Harmomeow-Craft-Launcher`。
>
> 初次阅读建议先看 [`PUBLIC-READING.md`](PUBLIC-READING.md)：说明哪些目录不随本仓发布及术语。

## 阅读顺序

1. [`项目总览与新人上手.md`](00-current/项目总览与新人上手.md) —— 定义、三个难点、端到端链路（App → `:game` → JVM → 桥 → 画面）、术语表。
2. [`现状基线.md`](00-current/现状基线.md) —— 模块、native 产物、命名、当前状态与关键结论。**状态/结论的唯一事实源**（机制/契约见 `20-design`，哈希/溯源见 `30-supply-chain`）；状态/结论冲突以它为准。
3. [`版本支持边界.md`](00-current/版本支持边界.md) —— MC 1.6.x–26.4.x 支持窗口、图形后端兼容性矩阵与三条切轴（LWJGL 1.13 / GL 1.17 / 窗口层 26.3）。
4. [`渲染链-结论.md`](20-design/render/gl-common/渲染链-结论.md) —— GL 与 Vulkan 两条渲染链。
5. [`已知限制与待解.md`](00-current/已知限制与待解.md) —— 平台无解、已定案不做、未测量；每条含当前现象 / 现状 / 重开条件。

## 当前状态

- **支持窗口**：MC **1.6.x–26.4.x**。
  - **1.6.x–1.12.2**：legacy LWJGL2 + gl4es。
  - **1.13–1.16.x**：LWJGL3 单代 3.4.3；1.15.x/1.16.x 的 2in1/tablet 自动档走 OpenGLv4 compat + `MEOW_GL_QUADS=1`（1.15 smart preflush / 1.16 none）；1.14 及更早/其它设备走 gl4es FPE。
  - **1.17–26.1**：LWJGL3 单代 3.4.3；有桌面 GL 走系统桌面 GL（core），无桌面 GL 走 GL4ES core。
  - **26.2**：LWJGL3 单代 3.4.3；有桌面 GL 走桌面 GL，无桌面 GL（手机等）自动档走 Vulkan（GL4ES 不可用）。
  - **≥26.3**：SDL3；自动档走 Vulkan（2in1/tablet 可回退桌面 GL；无桌面 GL 设备无可用 GL 回退）。
- **运行时**：官方 OpenJDK 26 + legacy Java 8，自持、零黑箱。
- **当前能力**：原版 / Fabric / Forge（1.7–1.20.1）/ NeoForge（1.20.2+）应用内安装；OpenGLv4（桌面 GL）/ GL4ES / Vulkan 渲染后端与自动选择 + 自编 SDL3 窗口层；离线与微软账户；版本隔离、显示缩放、全屏、触屏与虚拟按键。
- **验收状态**：见 [`现状基线.md`](00-current/现状基线.md) §5（当前产物、验收与限制均以该节为准）。
- **限制与未决**：见 [`已知限制与待解.md`](00-current/已知限制与待解.md)。

## 目录

```
notes/
├── README.md                 ← 本文件
├── PUBLIC-READING.md         ← 公开版说明（哪些不发布、术语对照）
├── 00-current/               ← ★ 当前结论（唯一事实源 + 工程规范 + 限制 + 两根清单）
├── 20-design/                ← 设计 / 机制 / 契约（当前事实）
│   ├── launch/               ← 启动链 / 决策与不变量 / 术语 / 账户
│   ├── install/              ← 安装链 / Forge ≥1.13 方案 / 下载器 / 安装进度
│   ├── runtime/              ← JRE / 工具 JVM / 平台伪装 / ASM / JRE 类补丁 / JVM 编码
│   ├── storage/              ← 游戏目录兼容契约 / 运行目录与缓存 / 实例与全局设置存储
│   ├── render/               ← gl-common（渲染链/跨后端）+ glfw / sdl3 / vulkan / gl4es / shaderc
│   ├── lwjgl/                ← LWJGL2/3 自编与世代管理
│   ├── perf/                 ← 性能现状与调优 / glthread-GL-guard
│   └── input/                ← 鼠标 / 触屏 / 键盘
├── 30-supply-chain/          ← 依赖溯源 / SBOM
├── 40-adaptation/            ← 鸿蒙环境适配
├── 50-engineering/           ← 工程手册（代码结构/编码、构建安装、可复现标准、协作与子 agent）
├── notes-tools/              ← 文档检查与重构脚本（MIT）
└── 90-archive/               ← 归档（历史；非当前事实）
    ├── research/             ← 外部参考研究与排查方法论（原 10-research/）
    └── analysis/             ← 本项目分析 / 取证 / 复盘 / 历史方案，按领域分目录
```

## 按主题查找

### 结论层（`00-current/`）

| 查阅内容 | 对应文档 |
|---|---|
| 结论层索引（活状态四家 + 工程规范 + 两根） | [`00-current/README.md`](00-current/README.md) |
| 模块 / native 产物 / 命名 / 当前定论 | [`现状基线.md`](00-current/现状基线.md) |
| 工程身份、协作与提交、工作区、Agent 边界、文档/验证 meta 规则 | [`工程与规范.md`](00-current/工程与规范.md) |
| 已知限制 / 待解 | [`已知限制与待解.md`](00-current/已知限制与待解.md) |
| 项目全貌 / 端到端链路 / 术语 | [`项目总览与新人上手.md`](00-current/项目总览与新人上手.md) |
| MC 版本支持边界 / 图形后端兼容性矩阵 | [`版本支持边界.md`](00-current/版本支持边界.md) |
| 运行时环境变量 / 调优开关（`MEOW_*` 等） | [`运行时环境变量.md`](00-current/运行时环境变量.md) |
| 设备操作 / 实机测试工作流（`devecocli` 截图裁剪、点击、日志；需拥有者明确同意） | [`设备操作测试指南.md`](00-current/设备操作测试指南.md) |

### 工程手册（`50-engineering/`）

| 查阅内容 | 对应文档 |
|---|---|
| 代码结构、命名、ArkTS/UI/输入/窗口约定 | [`代码结构与编码规范.md`](50-engineering/代码结构与编码规范.md) |
| 构建、安装、`hdc`、部署顺序、版本/卸载 | [`构建安装与设备.md`](50-engineering/构建安装与设备.md) |
| 运行时/启动报错速查（稳定诊断串 → 第一判定） | [`排障速查.md`](50-engineering/排障速查.md) |
| 自编件可复现性口径、环境指纹与验收 | [`可复现性标准.md`](50-engineering/可复现性标准.md) |
| 子 agent 分工、搜索纪律、派活与交付路径 | [`协作与子agent.md`](50-engineering/协作与子agent.md) |

### 启动（`20-design/launch/`）

| 查阅内容 | 对应文档 |
|---|---|
| 某版本 + 加载器走哪条路、判据在哪个函数 | [`启动链-总览.md`](20-design/launch/启动链-总览.md) |
| 当前定案、不变量与边界 | [`决策与不变量.md`](20-design/launch/决策与不变量.md) |
| 术语（classpath 三态、世代、参数、安装链等） | [`术语与定义.md`](20-design/launch/术语与定义.md) |
| 离线账户 + 微软登录 | [`账户系统-方案.md`](20-design/launch/账户系统-方案.md) |
| 加载器机制的分析/取证/历史 | [`90-archive/analysis/launch/`](90-archive/analysis/launch/) |

### 安装（`20-design/install/`）

| 查阅内容 | 对应文档 |
|---|---|
| 四类应用内安装（入口 / 判型 / 产物 / 幂等 / 失败诊断） | [`安装链-总览.md`](20-design/install/安装链-总览.md) |
| Forge ≥1.13 的世代机制、processor 链与安装/启动方案（含契约） | [`Forge-1.13及以上-方案.md`](20-design/install/Forge-1.13及以上-方案.md) |
| 下载器可靠性 / 安装进度聚合 | [`下载器-可靠性方案.md`](20-design/install/下载器-可靠性方案.md)、[`安装进度-聚合方案.md`](20-design/install/安装进度-聚合方案.md) |

### 运行环境（`20-design/runtime/`）

| 查阅内容 | 对应文档 |
|---|---|
| JRE 供给 / 工具 JVM 载体 / 平台伪装 / ASM / JRE 类补丁 / JVM 编码 | [`环境与载体-方案.md`](20-design/runtime/环境与载体-方案.md) |

### 存储（`20-design/storage/`：游戏目录 / 运行目录 / 设置）

| 查阅内容 | 对应文档 |
|---|---|
| HMCL 双向兼容契约、游戏目录写入边界 | [`游戏目录兼容性-契约.md`](20-design/storage/游戏目录兼容性-契约.md) |
| 磁盘分两块：沙箱缓存（`mc-cp`/`mc-run`）vs 游戏根、逐目录职责、清缓存范围 | [`运行目录与缓存-方案.md`](20-design/storage/运行目录与缓存-方案.md) |
| 设置存哪（逐版本 `.hmmcraft` + 应用沙箱） | [`实例设置存储-方案.md`](20-design/storage/实例设置存储-方案.md) |

### 渲染（`20-design/render/`，公共层 + 技术栈）

| 查阅内容 | 对应文档 |
|---|---|
| GL / Vulkan 两条链与后端选择 | [`渲染链-结论.md`](20-design/render/gl-common/渲染链-结论.md) |
| GLFW 净室桥（stub + `libmeowcraftbridge.so`） | [`净室桥-设计.md`](20-design/render/glfw/净室桥-设计.md) |
| SDL3 桥接（解锁 MC 26.3+） | [`桥接-设计.md`](20-design/render/sdl3/桥接-设计.md) |
| Vulkan 后端：机制、上报面裁剪与边界 | [`后端-机制.md`](20-design/render/vulkan/后端-机制.md) |
| ≤1.16 / legacy 的 gl4es 落地 | [`legacy渲染-方案.md`](20-design/render/gl4es/legacy渲染-方案.md) |
| GL 3.2/3.3 core → GLES 3.2（手机路径） | [`GL33到GLES32后端-方案.md`](20-design/render/gl4es/GL33到GLES32后端-方案.md) |
| 1.21.1 + Create/Flywheel 崩溃与随包规避 | [`1.21.1崩溃-两条链与随包规避-方案.md`](20-design/render/gl-common/1.21.1崩溃-两条链与随包规避-方案.md) |
| gl4es / GLv4 修复与能力屏蔽（depth24、QUADS/静态 EBO、mipmap、glGetBooleanv、GL_RENDERER、雾） | [`深度缓冲-24位-修复.md`](20-design/render/gl4es/深度缓冲-24位-修复.md)、[`1.16.5-QUADS与Sodium-修复.md`](20-design/render/gl-common/1.16.5-QUADS与Sodium-修复.md)、[`纹理mipmap-MAX_LEVEL-修复.md`](20-design/render/gl4es/纹理mipmap-MAX_LEVEL-修复.md)、[`glGetBooleanv能力查询-修复.md`](20-design/render/gl4es/glGetBooleanv能力查询-修复.md)、[`GL能力屏蔽-规范.md`](20-design/render/gl-common/GL能力屏蔽-规范.md) |
| `libshaderc.so` 的 SPIRV-Tools 全量导出 | [`SPV全量导出-契约.md`](20-design/render/shaderc/SPV全量导出-契约.md) |
| 渲染分析/取证/复盘 | [`90-archive/analysis/render/`](90-archive/analysis/render/) |

### LWJGL / 性能 / 输入

| 查阅内容 | 对应文档 |
|---|---|
| LWJGL 单代 3.4.3 + 兼容 shim | [`LWJGL3世代管理-方案.md`](20-design/lwjgl/LWJGL3世代管理-方案.md) |
| LWJGL2 自编（1.6.x–1.12.2） | [`LWJGL2自编-方案.md`](20-design/lwjgl/LWJGL2自编-方案.md) |
| 当前性能事实、调优通道与平台能力判定 | [`性能现状与调优-总览.md`](20-design/perf/性能现状与调优-总览.md) |
| glthread / GL guard 机制与开关 | [`glthread-GL-guard-方案.md`](20-design/perf/glthread-GL-guard-方案.md) |
| 鼠标 / 触屏 / 键盘总览 | [`输入-总览.md`](20-design/input/输入-总览.md) |
| 性能实验、QoS/绑核、平台调研、崩溃记录 | [`90-archive/analysis/perf/`](90-archive/analysis/perf/)、[`90-archive/analysis/lwjgl/`](90-archive/analysis/lwjgl/)、[`90-archive/analysis/input/`](90-archive/analysis/input/) |

### 供应链 / 适配 / 归档

| 查阅内容 | 对应文档 |
|---|---|
| 每个 `.so` / `.jar` 从哪来、是否可控 | [`30-supply-chain/`](30-supply-chain/README.md) |
| 鸿蒙环境适配（改了什么、当前怎么工作、怎么构建） | [`40-adaptation/`](40-adaptation/README.md) |
| 外部项目研究与崩溃排查方法论（归档） | [`90-archive/research/`](90-archive/research/README.md) |
| 分析 / 取证 / 复盘 / 历史方案（归档，按领域） | [`归档总览`](90-archive/README.md)、[`analysis 索引`](90-archive/analysis/README.md) |

## 约定

1. **结论变了** → 先改 [`现状基线.md`](00-current/现状基线.md)，再回写对应文档。
2. **当前文档只写当前确定的事实**：不写日期、历次实测、旧版本/旧方案、更正/复盘/取证过程；分析记录进 `90-archive/`；同一机制只留一处权威表述，别处用指针。
3. **三道检查全绿**（从本仓根跑）：
   `python3 notes-tools/check_links.py .` +
   `python3 notes-tools/notes_stalepaths.py` +
   `python3 notes-tools/notes_statusdup.py`。
4. **写作规范**（活状态单一事实源 / 引用完整性 / 路径书写 / 归档分类）见 [`工程与规范.md`](00-current/工程与规范.md)。
5. **设计档命名与分区**：`20-design/` 按 `launch / install / runtime / storage / render / lwjgl / perf / input` 分模块；设计档文件名统一为 `<主题>-<类型>.md`（类型取 `总览 / 结论 / 设计 / 方案 / 机制 / 规范 / 契约 / 修复`），渲染再按技术栈分子目录；细则见 [`20-design/README.md`](20-design/README.md)。

## 许可

- 文档：**CC BY 4.0** —— 见 [`LICENSE`](LICENSE)
- `notes-tools/`：**MIT** —— 见 [`LICENSE-MIT`](LICENSE-MIT)
