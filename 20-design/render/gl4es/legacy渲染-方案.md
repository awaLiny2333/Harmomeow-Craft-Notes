# ≤1.16 legacy 正确渲染：GLES + gl4es

> 定位：**当前路径档**（≤1.16 / legacy 的 GLES + gl4es 集成契约与关键坑）。状态与验收矩阵见
> [`现状基线.md`](../../../00-current/现状基线.md) §5 第 2、8、26 条与 [`版本支持边界.md`](../../../00-current/版本支持边界.md)；产物/哈希见 [`per-so-catalog.md`](../../../30-supply-chain/per-so-catalog.md) / [`assets-digests.txt`](../../../30-supply-chain/assets-digests.txt)；
> 已知边界见 [`已知限制与待解.md`](../../../00-current/已知限制与待解.md) §C9/§C11。
> 调研与落地过程见归档 [`legacy渲染-gl4es-落地方案.md`](../../../90-archive/analysis/render/legacy渲染-gl4es-落地方案.md)；核心 GL 3.2/3.3 后端见 [`GL33到GLES32后端-方案.md`](GL33到GLES32后端-方案.md)。

## 1. 路线与平台事实

- MC ≤1.16 使用固定管线；GLES 3.2 无固定管线（`glMatrixMode` / `glEnableClientState` / `glFogfv` 等入口为 NULL）。系统桌面 GL 的 compat profile 走 Mesa Zink，Zink 的 compat/固定管线模拟不完整 ⇒ 贴图/文字错乱。
- 因此 ≤1.16 / legacy 走 **自编 gl4es（FPE）**：在 GLES 上用生成式 shader 仿真固定管线，绕开 Zink 的 compat 路径；同一 `libgl4es.so` 亦承载 1.17–26.1 的 GL 3.2/3.3 core 后端（运行期 `MEOW_GL3` 分流）；**26.2 起不在 GL4ES 支持面**（启动期 SIGSEGV；有桌面 GL 走桌面 GL，无桌面 GL 自动走 Vulkan）。
- **本机 GLES 栈也是 Mesa**：`libGLESv3.so`（Mesa ES 前端）→ `libgallium-25.0.1.so` → Zink → Vulkan → Maleoon 916。`GALLIUM_THREAD` 对 GL4ES 路径同样有效；「线程化渲染」逐版本开关对桌面 GL 与 GL4ES 后端都置 `GALLIUM_THREAD`。
- gl4es 不管 `OHNativeWindow` / EGL：宿主（桥）先建 GLES context + window surface 并 make current，再调 `initialize_gl4es()`。
- 设备门：无 `/system/lib64/libGLv4.so` 的设备（手机）不落桌面 GL；`≥26.3` 的 SDL3 / renderpearl 路径接不上 gl4es，自动档走 Vulkan。

## 2. 组件与构建

- **gl4es 源码**：`ref/gl4es` = 上游 ptitSeb/gl4es **v1.1.7**（`v1.1.6-91-g81547d98`，MIT），不依赖 glslang/SPIRV-Cross（FPE 用内建 `shaderconv.c` / `fpe_shader.c`）；core 后端运行期 `dlopen` 同目录 `libshaderc.so` + `libspirv-cross.so`。
- **构建**：`tools/gl4es/`（`NOX11=1 NOEGL=1 NO_INIT_CONSTRUCTOR=1`；工具链复用 `tools/sdl/sdl_ohos.toolchain.cmake` 做 OHOS→Linux 伪装，避免漏编 `glx/*`）；覆盖式 delta 在 `deltas/glcore/`；产物 `libgl4es.so` 随包（`libs/meowlwjgls/libs/arm64-v8a/`，`natives.manifest` tag `common`），`DT_NEEDED` 仅 `libc.so`。
- 当前能力组成 = [24-bit 深度缓冲](深度缓冲-24位-修复.md) + 1.16.5/Sodium 0.2.0 的 QUADS / 静态 EBO 快速路径 + mipmap/MAX_LEVEL + `glGetBooleanv` + `GL_RENDERER` 品牌化（逐项见 `现状基线.md` §5 第 26、36、37、38 条；操作见主仓 `tools/gl4es/README.md`）。
- **FPE `GL_RENDERER` 品牌化**：只改 FPE 的 `GL_RENDERER`（`GL4ES using <真实 GLES renderer>` → `Meowcraft GL4ES using <真实 GLES renderer>`）；`GL_VERSION` 仍为 `2.1 gl4es wrapper 1.1.7`，`GL_MAJOR_VERSION` / `GL_MINOR_VERSION` 与 `renderer_string[128]` 不变；core 后端（`meowcore`）不受影响。覆盖式 delta = `deltas/glcore/src/gl/getter.c`（相对上游 1 行）；宿主 EGL 复核与 F3 验收见 `现状基线.md` §5 第 38 条与主仓 `tools/gl4es/README.md`。

## 3. 集成契约

- **桥 `meowcraftbridge/egl_gl.c`**：`MEOWCRAFT_RENDERER=gl4es` → 建 **GLES** 上下文（`/system/lib64/libGLESv3.so`）；`MEOW_GL3=1` 时请求 ES 3.2（`EGL_CONTEXT_CLIENT_VERSION=3` + minor 2）并跳过 FPE init；`set_getprocaddress(eglGetProcAddress → dlsym(RTLD_DEFAULT) → dlsym(GLES))` + `set_getmainfbsize` → `initialize_gl4es()`（**必须 context 已 current**）；`LIBGL_*` 仅 gl4es 模式设置。
- **ArkTS `RendererPolicy`**：`glProfile` 永远按版本（`<1.17` compat / `≥1.17` core）；渲染后端（推荐 / OpenGLv4 / GL4ES / Vulkan）只切 lib/env。逐版本设置持久化到 `<gameRoot>/versions/<id>/.hmmcraft/instance-settings.json`（[`实例设置存储-方案.md`](../../storage/实例设置存储-方案.md) §3.1）。
- **库名与预 dlopen 一致性**：`-Dorg.lwjgl.opengl.libname` 与桥预 dlopen 的 `rendererSo` 必须一致；`gl4es` 档两处均为 `libgl4es.so`；GLFW 路径的 GL 取址经 `glfwGetProcAddress` 解析到 `libgl4es.so` 入口。
- **启动器拼行**（顺序）：`GALLIUM_THREAD` → `MEOW_GUARD_SYNC` → `MEOW_GL_QUADS=1`（仅 1.15.x/1.16.x GLv4）→ 能力屏蔽行 → 用户文本；`MEOW_GL3` 由「GL4ES」档对 1.17–26.1 自动置 1（见 `运行时环境变量.md`）。

## 4. 关键坑（复现必读）

1. GLES 后端必须用**系统** `/system/lib64/libGLESv3.so`；`ndk/libGLESv2.so` 会崩（`glCheckFramebufferStatus` 返回 0）。
2. `NOEGL` 下必须 `set_getprocaddress()`；不设则跳过硬件探测（`unknown renderer`）→ 渲染全黑。
3. `initialize_gl4es()` 必须在 GLES context **已 current 之后**调用（桥在 `egl_bind()` 里做）。
4. 桌面 GL 的 GL guard **只挂桌面 GL 路径**；GL4ES 路径无 guard，`GALLIUM_THREAD` 下的 staging 竞态无应用侧保护（在册，见 `已知限制与待解.md` §C9）。
5. 本配方为 RelWithDebInfo ⇒ 注释/行号也会影响产物 digest；改注释须一并重装并同步 digest（`tools/gl4es/README.md`）。

## 5. 当前验收与边界

- 已验矩阵（2in1 + 手机：1.16.5 / legacy / 1.7.10 OptiFine / 1.20.6 core 等；另 26.1 / 26.1.2 用户实机；**1.13 / 1.14 / 1.15 GL4ES 用户实机〔2in1〕**）与仍待验项以 `现状基线.md` §5 第 26 条为准；1.15.x/1.16.x 的 2in1/tablet 自动档走 OpenGLv4 compat（见 [`1.16.5-QUADS与Sodium-修复.md`](../gl-common/1.16.5-QUADS与Sodium-修复.md)）。
- **GL4ES 支持面、26.2 失败与 ≥26.3 路径**见 [`版本支持边界.md`](../../../00-current/版本支持边界.md) 与 [`已知限制与待解.md`](../../../00-current/已知限制与待解.md) §C19/§B11。
- 雾与能力查询相关当前限制：见 `已知限制与待解.md` §C12（OptiFine 平面雾变体）与 §C24（`glGetBooleanv` 未覆盖项）。

## 相关

[`渲染链-结论.md`](../gl-common/渲染链-结论.md) · [`GL33到GLES32后端-方案.md`](GL33到GLES32后端-方案.md) · [`gl4es固定管线雾-取证与修复.md`（归档）](../../../90-archive/analysis/render/gl4es固定管线雾-取证与修复.md) · [`版本支持边界.md`](../../../00-current/版本支持边界.md) · [`运行时环境变量.md`](../../../00-current/运行时环境变量.md) · [`已知限制与待解.md`](../../../00-current/已知限制与待解.md) §C9/§C11
