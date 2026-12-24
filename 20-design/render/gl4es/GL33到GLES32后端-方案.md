# GL 3.2/3.3 core → GLES 3.2 后端（一份 `libgl4es.so`）

> 定位：**当前机制 / 边界档**。状态与验收见 [`现状基线.md`](../../../00-current/现状基线.md) §5 第 26 条；产物/哈希见 [`per-so-catalog.md`](../../../30-supply-chain/per-so-catalog.md) / [`assets-digests.txt`](../../../30-supply-chain/assets-digests.txt)；
> 版本支持面见 [`版本支持边界.md`](../../../00-current/版本支持边界.md)；已知边界见
> [`已知限制与待解.md`](../../../00-current/已知限制与待解.md) §A8 / §C8–C10 / §C19 / §I；
> 方案过程、逐轮记录与证据见归档 [`GL33到GLES32-后端-方案.md`](../../../90-archive/analysis/render/GL33到GLES32-后端-方案.md)。
> ≤1.16 / legacy 的 FPE 路径见 [`legacy渲染-方案.md`](legacy渲染-方案.md)。

## 1. 范围

- **一份 `libgl4es.so`** 同时服务：
  - ≤1.16 与 1.6.x–1.12.2 legacy：FPE 固定管线路径（`MEOW_GL3` 关）；
  - **1.17–26.1**：GL 3.2/3.3 core → GLES 3.2 后端（运行期 `MEOW_GL3=1`）。
- 目标是让**没有 `/system/lib64/libGLv4.so` 的设备**也能跑 1.17–26.1；**26.2 起不在 GL4ES 支持面**（启动期 SIGSEGV；有桌面 GL 走桌面 GL，无桌面 GL 自动走 Vulkan）；2in1/tablet 上作为可选后端（自动档仍优先系统桌面 GL）。
- 分流信号：桥在 `JLI_Launch` 前已置 `MEOWCRAFT_GL_PROFILE=core|compat`；「GL4ES」档对 1.17–26.1 自动置 `MEOW_GL3=1`；桥据此建 ES 3.2 上下文并跳过 FPE init。
- 非目标：MC **26.2+** 的 GL4ES 支持（§C19）、MC ≥26.3 的 SDL3 / renderpearl 路径（接不上 gl4es，自动档走 Vulkan，§B11）；compute / tessellation / geometry shader（MC 不引用）；GL 4.x。

## 2. 架构

```
MC（Java：请求 GL 3.2/3.3 core）
   │  LWJGL 3.4.3：函数指针经 GLFW stub 的 glfwGetProcAddress 解析
   ▼
libgl4es.so ── 按 MEOW_GL3 / 请求版本分流 ──┬─ FPE 路径（≤1.16 / legacy，固定管线仿真）
                                            └─ CORE 路径（GL 3.2/3.3 → GLES 3.2）
   CORE 内部：
   A 入口层：156 个入口（MC union）分类转发
   B 拦截层：glShaderSource / glGetString(ii) / glGetIntegerv / 名字类（Attrib·Uniform·Block）
   C 着色器翻译：GLSL 150/330 →（升 450 + auto map）→ SPIR-V →（SPIRV-Cross）→ #version 320 es
   D 反射/名字表：per-program name → (location | binding)
   E 修面：版本串 / 扩展表 / limits / 错误
   ▼ dlopen("/system/lib64/libGLESv3.so")（宿主已建 ES 3.2 上下文）
Mesa ES 前端 → libgallium-25.0.1 → Zink → Vulkan → Maleoon 916
```

- 复用 gl4es 的 `loader.c`（dlopen GLES）、`gl_lookup.c`、env 机制、扩展表、FBO/buffer/texture 跟踪与既有“宿主自持 GLES 上下文 + `initialize_gl4es()`”集成；A–E 层为 core 专用，不用 FPE/renderlist。
- 着色器翻译依赖**运行期 `dlopen` 同目录**的 `libshaderc.so` + `libspirv-cross.so`（随包在 `meowjre` HSP 的 libs 下，与 MC 26.3 的 LWJGL shaderc/spvc 共用）；`libgl4es.so` 的 `DT_NEEDED` 仍仅 `libc.so`。
- 构建：`tools/gl4es/`（`--delta deltas/glcore`，`NOX11=1 NOEGL=1 NO_INIT_CONSTRUCTOR=1`；RelWithDebInfo ⇒ 注释/行号也影响 digest）。产物随包到 `libs/meowlwjgls/libs/arm64-v8a/libgl4es.so`，`natives.manifest` tag `common`。

## 3. GL 入口映射

- **数据来源**：`stuffs/research/gl4es/gl-entrypoints-*.txt` 与 `stuffs/research/gl4es/gl-entrypoints-summary.md`。入口数：1.17.1 = 100；1.19.4 = 107；1.21.1 = 107（与 1.19.4 相同）；1.21.11 = 124；**union = 156**。清单含 LWJGL Java 便捷方法，shim 只导出原生名。
- 分类：

| 类 | 含义 | 处置 | 规模 |
|---|---|---|---|
| A 直转 | ES 3.2 同名同义 | 表驱动 `dlsym` 转发（统一 trampoline） | 约 130 |
| B 微修转发 | 名字/参数微差 | 小 wrapper：`glClearDepth→glClearDepthf`、`glGetFloat→glGetFloatv`、`glDrawBuffer→glDrawBuffers`、`glMapBuffer→glMapBufferRange` | 4 |
| C 需模拟 | ES 无对应 | `glGetTexImage`（FBO + `glReadPixels` 方案；**当前实现仍为纯 no-op，若被调用会脏读未初始化缓冲**）、`glPolygonMode`（存状态；线框可不实现）、`glDrawPixels`（stub） | 3 |
| D 拦截 | 语义需改写 | 见下 | — |
| E 上报缺失 | 不列该 ARB ⇒ MC 走经典路径 | 扩展表不列：`ARB_direct_state_access`、`ARB_buffer_storage`、`ARB_vertex_attrib_binding`、`EXT_debug_label`、`ARB_debug_output`、`ARB_timer_query` | 6 类 |
| F 调试直转 | ES 3.2 core（KHR_debug） | 直转 `glDebugMessageCallback/Control`、`glPush/PopDebugGroup`、`glObjectLabel` | 5 |

- **D 拦截清单**：shader 源/编译/链接与日志（`glShaderSource`、`nglShaderSource`、`glCompileShader`、`glGetShaderiv`、`glGetShaderInfoLog`、`glCreateProgram`…`glLinkProgram`、`glGetProgramiv`、`glGetProgramInfoLog`）；名字类（`glBindAttribLocation`、`glGetAttribLocation`、`glBindFragDataLocation`、`glGetUniformLocation`、`glGetUniformBlockIndex`、`glUniformBlockBinding`、`glGetActiveUniformBlockName`）；状态查询（`glGetString`、`glGetStringi`、`glGetIntegerv`、`glGetIntegeri_v`）；`glGetError`。
- **版本差异**：1.19.4 与 1.21.1 的 GL 面相同；1.21.11 换成 UBO 上传 + 可选 DSA/`vertex_attrib_binding`/`buffer_storage`（后三者不报 ⇒ MC 走经典路径）。验证覆盖 1.21.1（普通 uniform 世代）与 1.21.11（UBO 世代）两端。

## 4. 着色器翻译

1. `glShaderSource` 记录源码与 program/shader 关联（vsh/fsh 同名 program 用于名字统一）。
2. 预处理：`#version 150|330` → `#version 450`（330 不允许 varying 的 `layout(location)` 与 UBO 的 `layout(binding)`）；保证 `#version` 是首行。
3. 编译到 SPIR-V：shaderc C API（`shaderc_compile_into_spv` + `set_auto_map_locations` / `set_auto_map_bindings` / `set_target_env(open_gl)`）。
4. SPIR-V → ESSL 320：SPIRV-Cross C API（`spvc_*`，目标 ES / version 320），同时反射出名字表。
5. ESSL 320 交真 GLES 的 `glShaderSource` / `glCompileShader`，结果与日志回给 MC；失败时打 `[meowcore] shader compile FAILED …` / `program link FAILED: …`（`srcLen` 为原 GLSL 字节数、`esslLen` 为译文长度，`esslLen=0` ⇒ 翻译阶段失败）。
6. 按 `(stage, 源码 hash)` 缓存翻译产物与 ESSL 文本。

**跨 stage 绑定一致性**：glslang 的 `auto_bind_uniforms` 按阶段、按首次引用顺序编号 ⇒ 同名块/采样器在 VS 与 FS 可能得到不同 binding。core 用两个**进程级按名表**修：
- `mc_remap_block_bindings()`：按 UBO 块名统一各 stage 的 `layout(binding=)`；
- `mc_remap_opaque_bindings()`：对不透明采样器按名统一 `layout(binding=)`；表满则不改（fail-safe）。

**已验证**：`#moj_import` 已由 MC 展开；译文 UBO 块名/采样器名/普通 uniform 名逐名保留（SPIRV-Cross 只改 UBO 实例名为 `_NN`）；1.17.1–1.21.11 样例 726/726 翻译成功；真机 ES 3.2 编译+链接 OK，按名解析可查。

## 5. 名字 / 位置映射

per-program 表：`attrs[]`（name→location）、`varyings[]`（vsh out / fsh in 同号）、`fragOut[]`、`uniforms[]`（非不透明 uniform）、`blocks[]`（blockName→binding）、`samplers[]`（name→binding）。翻译期由 auto-map + SPIRV-Cross 反射填充；`glGetUniformLocation` 等可能早于 link 调用 ⇒ 编译阶段按 stage 暂存、link 时合并。

语义：
- `glBindAttribLocation(p, idx, name)`：记录 `name`、忽略 `idx`（按名分配 location）；`glGetAttribLocation` 查表，未命中返回 `-1`。
- Sodium 会把 `a_PosId/a_Color/a_TexCoord/a_LightCoord` 绑到 1–4 且不 query ⇒ 顶点阶段在 `mc_strip_vertex_input_locations` 剥掉烘焙 location，再由 `glBindAttribLocation` 转发绑定；片元阶段 `glBindFragDataLocation` 转发并仅在原始 shader 未声明任何 `layout(location=) out` 时剥 `out` location。
- `glGetUniformLocation`：处理数组名（`Foo[0]`）与结构体成员（`inst.Member`）；SPIRV-Cross 把 UBO 实例名改成 `_NN` ⇒ 存在别名映射。
- `glUniformBlockBinding` / `glGetActiveUniformBlockName`：按表处理/反查。
- `glMultiDrawElementsBaseVertex` 用 ES 3.2 core 的 `glDrawElementsBaseVertex` 循环（`…EXT` 变体不可移植：手机 OHOS GLES wrapper 会静默吞掉且不置 GL 错误；运行期探测不可行）。

## 6. 能力 / 版本 / 扩展 / 错误修面

- **版本与 GLSL**：`GL_VERSION` = 3.3、`GL_SHADING_LANGUAGE_VERSION` = 3.30、`GL_MAJOR/MINOR_VERSION` = 3/3；`GL_RENDERER` / `GL_VENDOR` 透传设备真值。
- **扩展表**：以真实 ES 3.2 扩展表打底；`GL_KHR_debug` 如实上报；**不列** `ARB_direct_state_access` / `ARB_buffer_storage` / `ARB_vertex_attrib_binding` / `EXT_debug_label` / `ARB_debug_output` / `ARB_timer_query`（让 MC 走经典路径）。只做“真→假”，不伪造。
- **limits**：`GL_MAX_*` 以真 ES 值透传；不提供的能力对应 limit 报 0。
- **`glGetError`**：透传真 GLES 错误，wrapper 内部先清自身产生的错误。MC 1.21.9+ 会主动 `glGetError` 并在非 0 时抛 `IllegalStateException`。
- **桌面-only cap / legacy 常量**：`glEnable/glDisable` 经 `mc_cap_desktop_only` 吞掉桌面-only cap（如 `GL_TEXTURE_CUBE_MAP_SEAMLESS`）；depth internalformat 映射覆盖 legacy `GL_DEPTH_COMPONENT32(0x81A7)`。
- **ES 非法 texImage 三元组**：`mc_es_depth_internalformat` 把桌面合法/ES 非法的 depth(stencil) 组合改写为 sized internalformat：`DEPTH_COMPONENT+FLOAT→DEPTH_COMPONENT32F`、`+UINT→DEPTH_COMPONENT24`、`+USHORT→DEPTH_COMPONENT16`、`DEPTH_STENCIL+U32_8→DEPTH24_STENCIL8`、`+FLOAT32_UINT_24_8_REV→DEPTH32F_STENCIL8`；覆盖 `mc_glTexImage2D`（仅非法时改写）与防御性 `mc_glTexStorage2D` / `mc_glRenderbufferStorage`。

## 7. 集成与开关

- 桥 `egl_gl.c`：`MEOW_GL3=1` 时建 **ES 3.2** 上下文（`EGL_CONTEXT_CLIENT_VERSION=3` + `EGL_CONTEXT_MINOR_VERSION=2`），gl4es `glXGetProcAddress` 改服务 `meowcore_*` 面，跳过 FPE init；`initialize_gl4es()` 时序不变（context current 之后）。
- 启动器：`-Dorg.lwjgl.opengl.libname=libgl4es.so`；`MEOW_GL3` 由「GL4ES」档对 1.17–26.1 自动置 1（启动期开关，非逐帧调优）；不注入额外 env。
- 当前后端选择：无桌面 GL 的设备在 1.17–26.1 自动档落 GL4ES core；26.2 无桌面 GL 自动档走 Vulkan；2in1/tablet 默认桌面 GL，GL4ES 可选；≥26.3 自动档默认 Vulkan。`MEOW_GL3` / `MEOWCRAFT_GL_PROFILE` 见 [`运行时环境变量.md`](../../../00-current/运行时环境变量.md) §1。
- **glthread**：core 的 GLES 栈也是 Mesa/Zink ⇒ `GALLIUM_THREAD=1` 对 core 有效（1.20.6 + Fabric + Sodium 实测 50–60 → 90 FPS）；GL4ES 路径无 GL guard，`GALLIUM_THREAD` 下的 staging 竞态无应用侧保护（在册，§C9/C10）。
- **LWJGL 取址**：MC ≤1.21.x 走 GLFW，GL 函数指针经 `glfwGetProcAddress`（GLFW stub/桥）解析；`-Dorg.lwjgl.opengl.libname` 只是库名/兜底。MC ≤1.21.x 的函数指针变体（如 `nglShaderSource`）最终调原生名，shim 只需导出原生名。

## 8. 当前验收与边界

- **已验**：2in1 与手机（HUAWEI Mate XT）各 1.17.1 / 1.19.4 / 1.20.6 / 1.21.10 可进世界；26.1 / 26.1.2 用户实机 GL4ES core 可正常进世界游玩；26.2 同路径启动期 Render 线程 SIGSEGV（未进入世界）。验收状态以 `现状基线.md` §5 第 26 条为准。
- **未验 / 限制**：1.18.x、1.20.x 与 1.21.x 其余（含 1.21.11）、26.1.1 未验；性能未测；**GL4ES 支持 1.17–26.1；26.2 起不在支持面**（§C19）。
- **残留风险**：`DEPTH_COMPONENT32F` 仅在 Mate XT / MateBook Fold 两台上被证可作渲染目标；若遇不接受的驱动，退路 = 把 FLOAT 映射换成 `DEPTH24_STENCIL8`（同映射表）。采样器重编号依赖 MC 自行 `glUniform1i` 绑定（低风险）；绑定表满则不改（fail-safe）。
- **入口缺口（在册）**：`meowcore_GetProcAddress` 只按裸名查包装表 / `dlsym(libGLESv3.so)`，都不中即返回**空操作**（永不 NULL）⇒ 未包装且设备只导出 `…EXT` 的入口会静默失效；`glBufferStorage`（被不报 `ARB_buffer_storage` 挡住）、`glGetQueryObjectiv/i64v`（被 `ARB_timer_query` 门住）当前不触发；`glGetTexImage` 为纯 no-op（未证被调用）；`glEnable/glDisable` 表外桌面 cap 会透传（≥1.21.9 可能被 MC 的 `glGetError` 抓到）；详见 [`已知限制与待解.md`](../../../00-current/已知限制与待解.md) §I。
- **MC 资源侧现象**：1.21.10 的 `Couldn't find source for VERTEX/FRAGMENT shader (minecraft:core/position_tex_color)` 对应源在 jar 中完整，不归本后端。

## 相关

[`渲染链-结论.md`](../gl-common/渲染链-结论.md) · [`legacy渲染-方案.md`](legacy渲染-方案.md) · [`1.16.5-QUADS与Sodium-修复.md`](../gl-common/1.16.5-QUADS与Sodium-修复.md) · [`现状基线.md`](../../../00-current/现状基线.md) §5 第 26 条 · [`版本支持边界.md`](../../../00-current/版本支持边界.md) · [`运行时环境变量.md`](../../../00-current/运行时环境变量.md)（`MEOW_GL3` / `GALLIUM_THREAD`）
