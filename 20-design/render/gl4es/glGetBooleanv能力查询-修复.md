# gl4es：`glGetBooleanv` 桌面能力查询修复（Sodium 1.16.5 雾缺失）

> 机制 / 边界档；实机状态见 [`现状基线.md`](../../../00-current/现状基线.md) §5 第 37 条；随包件/哈希见 [`per-so-catalog.md`](../../../30-supply-chain/per-so-catalog.md) 与主仓 `tools/gl4es/README.md`，
> 已知边界见 [`已知限制与待解.md`](../../../00-current/已知限制与待解.md) §C24；操作见主仓 `tools/gl4es/README.md`。
> 诊断取证与独立审查见归档 [`gl4es-glGetBooleanv能力查询修复.md`](../../../90-archive/analysis/render/gl4es-glGetBooleanv能力查询修复.md)。

## 1. 根因

- 1.16.5 Fabric + Sodium 0.2.0 + GL4ES 的远处水面缺浅蓝雾（偏暗发紫）；OpenGLv4 正常，去掉 Sodium 后 GL4ES 也正常 —— 与雾公式、`GL_TEXTURE_MAX_LEVEL` 无关。
- gl4es 的 `glGetBooleanv` 把 pname 直接转发 GLES；`GL_FOG` 等桌面能力枚举在 GLES 不存在，**不写回 `params`**。LWJGL 用零初始化缓冲调用，读到 false。
- Sodium 的 `ChunkRenderShaderBackend.createShaders()` 预编译 NONE / LINEAR / EXP2 三套 chunk 程序，`begin()` 每帧按 `LegacyFogHelper.getFogMode()` 选择；`getFogMode()` 先查 `GL_FOG`，为 false 即返回 `NONE`。
- NONE 变体没有 `USE_FOG` 定义，因此没有 `u_Fog*` uniform；这是选中 NONE 的正常结果，不是 `#ifdef USE_FOG` 或 uniform 丢失。
- 这是 gl4es 对桌面 GL 能力查询的通用缺口，同族枚举（`GL_ALPHA_TEST` / `GL_LIGHTING` / `GL_CLIP_PLANE*` / client arrays 等）同受影响。

## 2. 修复

- 覆盖式 delta `deltas/glcore/src/gl/wrap/gles.c`（基于上游同名文件，只新增 helper 与 getter 分支，无删除）。
- `meow_gl_is_emulated_capability(pname)`：与 `gl4es_glIsEnabled` 对齐的 **71 个**能力枚举（`GL_FOG`、`GL_ALPHA_TEST`、`GL_AUTO_NORMAL`、`GL_BLEND`、`GL_CULL_FACE`、`GL_DEPTH_TEST`、`GL_STENCIL_TEST`、`GL_LIGHTING`、`GL_LIGHT0..7`、`GL_CLIP_PLANE0..5`、`GL_TEXTURE_GEN_S/T/R/Q`、`GL_COLOR_MATERIAL`、`GL_COLOR_SUM`、`GL_POINT_SPRITE`、`GL_PROGRAM_POINT_SIZE`、client arrays、`GL_TEXTURE_1D/2D/3D/CUBE_MAP`、`GL_MAP1/2_*`、`GL_VERTEX_PROGRAM*` 等）。
- `gl4es_glGetBooleanv`：pname 命中上述清单且 `params != NULL` 时取 `gl4es_glIsEnabled(pname)`，**归一化为 `GL_TRUE`/`GL_FALSE`（0/1）** 写入 `params[0]`；`glIsEnabled` 对纹理能力仍返回原始位掩码（2/4/16，上游既有行为），getter 不透传位掩码。其它 pname 仍走 GLES。
- 不新增环境变量；`MEOW_FOG_TRACE` / `MEOW_FPE_TRACE` 仍只是诊断开关。

## 3. 边界

- 只覆盖**能力枚举**；清单与 `glIsEnabled` 的 71 项手工对齐。
- 既有未覆盖项（[`已知限制与待解.md`](../../../00-current/已知限制与待解.md) §C24）：
  - `GL_FRAGMENT_PROGRAM_ARB`、`GL_TEXTURE_RECTANGLE_ARB`：`enable.c` 已跟踪，但 `glIsEnabled` 与本清单未覆盖；
  - 非能力类桌面布尔状态（如以 boolean 查询 `GL_FOG_MODE`）仍走 GLES；
  - `glGetIntegerv` / `glGetFloatv` 查询能力枚举（如 `GL_FOG`）未处理。
- `PUSH_IF_COMPILING` 先于新分支：显示列表编译/立即模式/待处理列表路径不触发 `glIsEnabled` 的 flush/error 分支。
- 行为变化面：对 GLES 也支持的能力（`GL_BLEND` / `GL_DEPTH_TEST` / `GL_TEXTURE_2D` 等），查询值取 gl4es 状态值（静态与宿主 EGL 探针核对一致）；实机回归记录见 `现状基线.md` §5 第 37 条。

## 4. 当前验证范围

- 宿主 EGL 探针：`GL_FOG` 的 `isEnabled=1 / getBooleanv=1`；`GL_TEXTURE_2D/3D/CUBE_MAP` 的 `getBooleanv=1`（`isEnabled` 仍 2/4/16）；显示列表、`glBegin/glEnd`、错误路径无回归。
- 实机：1.16.5 Fabric + Sodium 0.2.0、1.7.10 Forge + OptiFine、1.20.6 Fabric + GL4ES core 三组 GL4ES 回归均正常进世界/退出、无致命崩溃，状态以 `现状基线.md` §5 第 37 条为准。
