# 20-design / render — 渲染链与后端

本目录按**公共层 / 技术栈**分子目录，顶层只保留本索引（不放散文档）。

## 公共与跨后端（`gl-common/`）

- [渲染链-结论.md](gl-common/渲染链-结论.md) — GL 与 Vulkan 两条渲染链的并列架构、渲染后端选择与关键事实。
- [1.16.5-QUADS与Sodium-修复.md](gl-common/1.16.5-QUADS与Sodium-修复.md) — 1.15.x/1.16.x GLv4 compat 的 `GL_QUADS`、smart preflush 与 gl4es Sodium 0.2.0 修复。
- [1.21.1崩溃-两条链与随包规避-方案.md](gl-common/1.21.1崩溃-两条链与随包规避-方案.md) — 1.21.1 + Create/Flywheel 的两条独立链（厂商着色器编译器 / JVM C 堆越界写）、随包规避与判据。
- [GL能力屏蔽-规范.md](gl-common/GL能力屏蔽-规范.md) — 能力屏蔽的硬规则、操作步骤、禁止清单与边界。

## 按技术栈

### GLFW 净室桥（≤26.2 的窗口/GL 路径）

- [净室桥-设计.md](glfw/净室桥-设计.md) — 净室自研 lwjgl GLFW stub + `libmeowcraftbridge.so` 的当前契约、导出面与 ABI（不依赖 Pojav/Amethyst 与 `android/util`）。

### SDL3 桥（≥26.3）

- [桥接-设计.md](sdl3/桥接-设计.md) — 真 SDL3 fork（源 pin `release-3.4.22`，ABI 基线 `release-3.4.14` + 自写 ohos 驱动）；窗口/GL/输入/文本/grab/Vulkan 档机制与当前约束。

### Vulkan 后端

- [后端-机制.md](vulkan/后端-机制.md) — 本机 ICD 上报面裁剪、loader shim 的机制（门控修面 / F66 / F69 / F72 / F73–F74 / F105）、MC 侧需求与边界。

### GL4ES（FPE + GL3 core）

- [GL33到GLES32后端-方案.md](gl4es/GL33到GLES32后端-方案.md) — 一份 `libgl4es.so`：≤1.16/legacy 走 FPE、1.17–26.1 走 GL 3.2/3.3 core → GLES 3.2 的架构、入口/翻译/修面/边界（26.2+ 不走 GL4ES）。
- [legacy渲染-方案.md](gl4es/legacy渲染-方案.md) — ≤1.16 与 legacy 的 GLES + gl4es 路径、桥集成契约与关键坑。
- [深度缓冲-24位-修复.md](gl4es/深度缓冲-24位-修复.md) — gl4es 保留 24-bit 深度缓冲（`GL_OES_depth24` / RBO / depth 尺寸查询），修复 MC 1.16.5 Fancy 3D 云 Z-fighting。
- [纹理mipmap-MAX_LEVEL-修复.md](gl4es/纹理mipmap-MAX_LEVEL-修复.md) — `GL_TEXTURE_MAX_LEVEL` 与 mipmap 完整性：能力/目标单一决策与全部 mip 合成路径。
- [glGetBooleanv能力查询-修复.md](gl4es/glGetBooleanv能力查询-修复.md) — `glGetBooleanv` 桌面能力查询（71 项）由 gl4es 状态回答并归一化。

### Shaderc

- [SPV全量导出-契约.md](shaderc/SPV全量导出-契约.md) — `libshaderc.so` 必须导出 SPIRV-Tools C API 全量 `spv*`（MC 26.4 的 SPV 校验）。

## 命名与归档

- **命名**：`<主题>-<类型>.md`（类型见 [`../README.md`](../README.md)）；技术栈由所在子目录表达，文件名不重复目录前缀；跨后端文档统一放 `gl-common/`。
- 分析 / 取证 / 复盘类记录（SDL3 适配复盘、Vulkan 取证存档、26.x 渲染栈差异、gl4es 固定管线雾取证等）在 [`../../90-archive/analysis/render/`](../../90-archive/analysis/render/)；当前事实以本目录各现行文档与 [`现状基线.md`](../../00-current/现状基线.md) 为准。

上级索引见 [`../README.md`](../README.md)。
