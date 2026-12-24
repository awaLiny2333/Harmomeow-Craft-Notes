# gl4es：`glGetBooleanv` 桌面能力查询修复（Sodium 1.16.5 雾缺失）

> 已归档（2026-12-24；分析/历史记录，非当前事实。当前事实见 [gl4es-glGetBooleanv能力查询修复](../../../20-design/render/gl4es/glGetBooleanv能力查询-修复.md)。）

> 机制 / 原理档；当前随包件与实机状态见 [`../../00-current/现状基线.md`](../../../00-current/现状基线.md) §5 第 37 条，
> 边界见 [`../../00-current/已知限制与待解.md`](../../../00-current/已知限制与待解.md) §C24；操作/历史见主仓
> `tools/gl4es/README.md`，诊断取证与独立审查见 `stuffs/research/gl4es/fog-diag/review.md`、`stuffs/research/gl4es/fog-diag/resolution.md`。

## 1. 现象与根因

- 1.16.5 Fabric + Sodium 0.2.0 + GL4ES：远处水面/岸线没有正常浅蓝雾，偏暗发紫；切 OpenGLv4 正常；
  临时移除 Sodium 后 GL4ES 也正常（FPE 固定管线雾正常）。PR #10 的 `MEOW_TEX_MAX_LEVEL` 开关
  对现象无影响。
- **根因不在雾公式，也不在 MAX_LEVEL**，而在 **`glGetBooleanv` 的桌面能力查询**：
  - gl4es 的 `glGetBooleanv` 把 pname 直接转发 GLES；`GL_FOG` 等桌面能力枚举在 GLES 中不存在，
    **GLES 不写回 `params`**。LWJGL 的 `glGetBoolean` 用 `calloc(1)` 的零初始化缓冲调用
    `nglGetBooleanv`，因此读到 false（诊断行 `[fogdiag] get-booleanv GL_FOG -> 0`）。
  - Sodium 的 `ChunkRenderShaderBackend.createShaders()` **预编译 NONE / LINEAR / EXP2 三套** chunk 程序；
    `begin()` 每帧按 `LegacyFogHelper.getFogMode()` 选择程序。`getFogMode()` 先查 `GL_FOG`，false 时
    直接返回 `ChunkFogMode.NONE`，于是每帧选中 NONE 变体。
  - NONE 变体本来就没有定义 `USE_FOG`，因此没有 `u_FogColor/u_FogEnd/u_FogLength/u_FogDensity`；
    原始源码中的 `#ifdef USE_FOG` 保留，链接出的 parent 27 只有 5 个非雾 uniform
    （`u_ModelViewProjectionMatrix / u_ModelScale / u_TextureScale / u_BlockTex / u_LightTex`）。
    **这不是 `USE_FOG` define 丢失**，是选中 NONE 的正常结果。
  - OpenGLv4 走 Mesa 桌面 GL，`glGetBooleanv(GL_FOG)` 正确返回 true → Sodium 选 `LINEAR` → 雾正常。
- 这是 **gl4es 对桌面 GL 能力查询的通用缺口**，不是 Sodium 特例；同一问题也会影响查询
  `GL_ALPHA_TEST` / `GL_LIGHTING` / `GL_CLIP_PLANE*` / client arrays 等 gl4es 自己模拟的能力。

## 2. 修复：能力查询统一由 gl4es 状态回答并归一化

- 新增覆盖式 delta `deltas/glcore/src/gl/wrap/gles.c`（基于上游 `src/gl/wrap/gles.c`；上游为手维护文件，
  delta 仅新增 helper + getter 分支，无删除）。
- `meow_gl_is_emulated_capability(pname)`：列出与 `gl4es_glIsEnabled` 完全一致的 71 个能力枚举，
  包括 `GL_FOG`、`GL_ALPHA_TEST`、`GL_AUTO_NORMAL`、`GL_BLEND`、`GL_CULL_FACE`、`GL_DEPTH_TEST`、
  `GL_STENCIL_TEST`、`GL_LIGHTING`、`GL_LIGHT0..7`、`GL_CLIP_PLANE0..5`、`GL_TEXTURE_GEN_S/T/R/Q`、
  `GL_COLOR_MATERIAL`、`GL_COLOR_SUM`、`GL_POINT_SPRITE`、`GL_PROGRAM_POINT_SIZE`、client arrays、
  `GL_TEXTURE_1D/2D/3D/CUBE_MAP`、`GL_MAP1/2_*`、`GL_VERTEX_PROGRAM*` 等。
- `gl4es_glGetBooleanv`：若 `params != NULL` 且 pname 属于上述能力，取
  `gl4es_glIsEnabled(pname)` 的状态，**并归一化为 `GL_TRUE`/`GL_FALSE`（0/1）** 写入 `params[0]`：
  `glIsEnabled` 对 `GL_TEXTURE_2D/3D/CUBE_MAP` 返回原始位掩码（2/4/16）是上游既有行为，getter 不直接透传。
  其它非能力 pname 仍走 GLES。
- 修复不是只特判 `GL_FOG`；无新增环境变量，`MEOW_FOG_TRACE` / `MEOW_FPE_TRACE` 仍只是诊断开关。

## 3. 边界

- 只覆盖**能力枚举**，且清单与 `glIsEnabled` 的 71 项手工对齐（建议后续加静态一致性测试）。
- 既有未覆盖项（见 `已知限制与待解.md` §C24）：
  - `GL_FRAGMENT_PROGRAM_ARB`、`GL_TEXTURE_RECTANGLE_ARB`：gl4es `enable.c` 已跟踪，但 `glIsEnabled`
    与新清单都未覆盖；
  - 非能力类桌面布尔状态（如 `GL_FOG_MODE` 作为 boolean 查询）仍走 GLES；
  - `glGetIntegerv`/`glGetFloatv` 查询能力枚举（如 `GL_FOG`）仍未处理。
- `PUSH_IF_COMPILING` 先于新分支：显示列表编译/立即模式/待处理列表路径不会触发 `glIsEnabled` 的
  flush/error 分支；宿主探针已验证显示列表回放、`glBegin/glEnd`、`glGetError` 无回归。
- 行为变化面：对 GLES 也支持的能力（如 `GL_BLEND`、`GL_DEPTH_TEST`、`GL_TEXTURE_2D`），查询从 GLES
  返回值改为 gl4es 状态值；静态核对同步一致，仍需 1.7.10/1.20.6 等实机回归确认。

## 4. 验证与取证

- 诊断构建（`stuffs/research/gl4es/fog-diag/`）分三步：
  1. `fogdiag`：地形走 Sodium custom shader（`glsl_prog=27`，gl4es clone 60/63）；gl4es 收到
     正确 `glFog` 状态（`mode=0x2601 start=132 end=176 color=(0.716,0.816,1)`）；
  2. `fogdiag2`：parent/clone 程序 uniform 列表只有 5/6 个非雾 uniform，确认当前选中的是 NONE 变体；
  3. `fogdiag3`：`glGetBooleanv(GL_FOG) -> 0`，原始源码 `frag_define_USE_FOG=0` /
     `frag_ifdef_USE_FOG=1`；日志中 MODE/END 查询来自 `getFogCutoff()`，NONE 的 `setup()` 不查
     START/COLOR/DENSITY，故不是另一处缺口。
- 独立审查（`stuffs/research/gl4es/fog-diag/review.md`）确认根因链、71/71 清单对齐、副作用边界；指出并已修复：
  - Major-1：`GLboolean` 未归一化（纹理能力返回 2/4/16）→ 已改 `? GL_TRUE : GL_FALSE`；
  - Major-2：旧路径构建/账本不一致 → 在规范路径 `stuffs/research/gl4es/fog-diag/` 2× 干净重建
    （`out6/out7`、tag `...-glbool2`），二进制内嵌路径均为规范目录。
- 宿主 EGL 探针（`stuffs/research/gl4es/fog-diag/review-tmp/new2-hosttest.txt`）：`GL_FOG isEnabled=1/getBooleanv=1`；
  `GL_TEXTURE_2D/3D/CUBE_MAP getBooleanv=1`（`isEnabled` 仍 2/4/16）；显示列表/`glBegin`/错误路径无回归。
- 实机：旧 `glbool` 由用户 1.16.5 + Sodium 目视通过（无致命崩溃；日志 138 次已处理 `signo(11)` 与修复前
  一致）；`glbool2` 由用户 2026-12-24 完成 1.16.5 Fabric + Sodium 0.2.0、1.7.10 Forge + OptiFine、
  1.20.6 Fabric + GL4ES core 三组回归，均正常进世界/退出、无致命崩溃（日志见主仓 `Harmomeow-Craft-Launcher/.logs/` 下 2026-12-24 04:08/04:10/04:12 三份 hilog）。
