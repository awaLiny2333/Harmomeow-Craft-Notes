# 20-design — 设计 / 机制 / 契约

> 本区是**设计 / 机制 / 契约层**：每篇只写**当前确定的设计、机制、契约与边界**；不写日期、历史、旧方案、调研或取证过程（这些在 [`../90-archive/`](../90-archive/README.md)）。
> **现役真相**以 [`现状基线.md`](../00-current/现状基线.md) 为准；外部项目研究归档在 [`../90-archive/research/`](../90-archive/research/README.md)。
> 下表只给一句提要；**逐篇索引以各模块的 `README.md` 为准**。

| 模块 | 放什么 |
|---|---|
| [`launch/`](launch/README.md) | 启动链 / 决策与不变量 / 术语 / 账户 |
| [`install/`](install/README.md) | 安装链 / Forge ≥1.13 安装与启动方案 / 下载器 / 安装进度 |
| [`runtime/`](runtime/README.md) | 运行环境与载体：JRE 供给与选择 / 工具 JVM / 平台伪装 / ASM / JRE 类补丁 / JVM 编码 |
| [`storage/`](storage/README.md) | 游戏目录兼容契约 / 运行目录与缓存 / 实例与全局设置存储 |
| [`render/`](render/README.md) | 渲染：`gl-common/`（渲染链 / 跨后端）+ `glfw/`、`sdl3/`、`vulkan/`、`gl4es/`、`shaderc/` |
| [`lwjgl/`](lwjgl/README.md) | LWJGL jar/native 自编与世代管理（现代单代 3.4.3 + legacy LWJGL2） |
| [`perf/`](perf/README.md) | 当前性能事实与调优、glthread / GL guard |
| [`input/`](input/README.md) | 输入总览（鼠标 + 触屏 + 键盘） |

## 命名规范（`20-design/` 设计档）

- **文件名 = `<主题>-<类型>.md`**；`<类型>` 取 **`总览 / 结论 / 设计 / 方案 / 机制 / 规范 / 契约 / 修复`**。
- **文件名不重复所在目录的技术栈/领域名**：如 `render/glfw/净室桥-设计.md`、`render/gl4es/legacy渲染-方案.md`；专名保留官方大小写（`GLFW`、`SDL3`、`Vulkan`、`GL4ES`、`gl4es`、`GL33`、`GLES32`、`LWJGL`、`glthread`、`Sodium`、`SPV`、`Forge`、`Fabric`、`JRE`、`ASM`）。`lwjgl/LWJGL2自编-方案.md`、`LWJGL3世代管理-方案.md` 的 `LWJGL2/3` 是产品/世代名，不算重复目录名。
- **参考/定案类** `术语与定义.md`、`决策与不变量.md` 作为类型本身保留原名。
- **`<类型>` 是文件名的末段**，主题可为复合词（如 `下载器-可靠性方案.md`、`安装进度-聚合方案.md`）；文件名以 `-方案` / `-总览` / `-契约` 等类型后缀结尾即合规。
- **渲染按公共层 / 技术栈分目录**：`gl-common/`（渲染链与跨后端：`渲染链-结论`、`1.16.5` / `1.21.1` 修复、`GL能力屏蔽`）、`glfw/`（净室桥）、`sdl3/`（26.3+ 桥）、`vulkan/`、`gl4es/`（FPE + GL3 core）、`shaderc/`；`render/` 顶层只留 `README.md`。
- 本项目的分析、取证、复盘、实验记录进 `90-archive/analysis/<area>/`；外部项目参考研究与排查方法论进 `90-archive/research/`。

**归档**：[`../90-archive/`](../90-archive/README.md)。
