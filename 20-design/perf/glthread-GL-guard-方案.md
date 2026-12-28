# glthread 与 GL guard（应用侧补偿）

> 定位：Mesa glthread（`GALLIUM_THREAD=1`）崩溃 / 贴图损坏的根因、应用侧 **GL guard** 转发层的当前机制、同步策略与边界。
> 权威：验收状态与限制见 [`现状基线.md`](../../00-current/现状基线.md) §5 第 16、39、42、43、47、48 条、[`已知限制与待解.md`](../../00-current/已知限制与待解.md) §A11 / §C9 / §C10 / §C21 / §C22 / §C25；开关见 [`运行时环境变量.md`](../../00-current/运行时环境变量.md) §1（`MEOW_GUARD_SYNC`、`GALLIUM_THREAD`、`MEOW_GL_QUADS`、`MEOW_GL_QUADS_PROG`、`MEOW_GL_PERF_DEFAULT`、`MEOW_SKIP_REDUNDANT_CLEAR`、`MEOW_DEFER_CLEAR`、`MEOW_FBO0_INVALIDATE`、`MEOW_TBDR_INVALIDATE`、`MEOW_GL_PROFILE`、`MEOW_FIX_*`、`MEOW_OPT_ZERO_WEIGHT`）。
> 分析/证据记录（归档，非当前事实）：[`glthread崩溃-Bug报告.md`](../../90-archive/analysis/perf/glthread崩溃-Bug报告.md)、[`glthread-GL-guard-方案.md`](../../90-archive/analysis/perf/glthread-GL-guard-方案.md)。

## 0. 根因与补偿原理

- **根因**：Mesa 25.0.1 `tc_texture_subdata` 的 **renderpass staging 分支**（`parse_renderpass_info && tc->in_renderpass`）越界读 `layer_stride * box->depth`（padding 行）＋前端线程直调 `pipe->buffer_subdata` 与 TC worker 竞态 → 间歇读未映射内存 / 贴图损坏。上游 `5983a554616d` 修复两者。
- **应用侧仍保留补偿**：系统 Mesa 不能由 App 更新。
- **`glFlush` 为何有效**：`tc_flush` 置 `tc->in_renderpass=false` 并排空 batch，使后续上传走 `_tc_sync + pipe->texture_subdata` 安全路径；`glFinish` 更稳但 stall。
- **崩溃签名**：`libgallium-25.0.1.so` `zink_buffer_subdata`（`libgallium+0xE26CC4`）调 `memcpy` 读未映射内存。致命、变址崩溃落在 26.x；1.18.2 / 1.20.6 / 1.21.10 上只出现恒定 4 KB `---p` 页（HotSpot safepoint polling page，良性、可恢复）。

## 1. 组件与接管方式

- 新增 native **`libmeowglguard.so`**（由 `meowcraftlib` 的 CMake 构建、随 `meowjre` HSP 打包；**不在** `meowlwjgls` 扁平目录 / `natives.manifest` 里）。
- LWJGL 从 `-Dorg.lwjgl.opengl.libname` 指定的库解析全部 GL 函数（`LaunchDefaults.RENDERER_LIB` → `libmeowglguard.so`；桥预 dlopen 同一名字）。`GL.create()` 优先用该库导出的 `glXGetProcAddress`（再 `eglGetProcAddress`），失败才对该句柄 `dlsym`；LWJGL 3.4.3 有 2270 个槽。
- guard 行为：
  1. 加载时 `dlopen("libGLv4.so")`（按名；失败再绝对路径），解析**真** `glXGetProcAddress` / `eglGetProcAddress`。
  2. 导出 `glXGetProcAddress` / `glXGetProcAddressARB` / `eglGetProcAddress`：`name` ∈ 目标集合 → 返回 wrapper；否则返回真解析器结果（透传）。
  3. 导出 `glGetError` / `glGetString` / `glGetIntegerv`（透传，满足 LWJGL 必需入口）。
- **桥侧**：`meowjrebridge.cpp` 预 dlopen 目标为 `libmeowglguard.so`（在 screen init 前，保证 GL 符号全局）；`-Dorg.lwjgl.opengl.libname` 与「libname 必须 == rendererSo」自检同步；`MEOWCRAFT_RENDERER` 语义不变（GL 后端/profile 仍走 EGL/桥，不依赖装载名）。
- **gl4es 路径不经过 guard**：guard 只挂桌面 GL 路径（`openglv4`）。回滚 `RENDERER_LIB` → `RENDERER_LIB_REAL_GL` 会丢掉 QUADS 兼容层，不推荐用于 legacy compat（优先按 §2.5 回滚）。
- **路径不变量（必须遵守）**：**只要渲染后端是 `openglv4`，GL proc 取址就必须经过 `libmeowglguard.so`**。guard 是桌面 GLv4 的统一取址入口；任何新增/变更的窗口层、SDL 版本或 GL 加载方式都不得绕过它。26.4 的 `SDL_GL_LoadLibrary((ByteBuffer)null)` 曾使 SDL 直接使用系统 `libGLv4.so`、绕过 guard（26.3 因传入 LWJGL provider 的 guard 路径而未受影响）；现由 SDL 的 `OHOS_GL_LoadLibrary` 在 `MEOWCRAFT_RENDERER=openglv4` 时统一走 guard（无论 `path` 为空还是传入 guard 路径），并在 EGL init 前打开/校验 guard；`path` 为空且非 `openglv4` 仅打印告警、不改行为。机制见 [`桥接-设计.md`](../render/sdl3/桥接-设计.md) §2.10，验收见 [`现状基线.md`](../../00-current/现状基线.md) §5 第 41 条。**注意**：走 guard 不等于所有版本都 flush；同步策略仍按版本表（`guardNeedsSync` / `MEOW_GUARD_SYNC`）决定（1.16.x 与 1.17–1.21.x 为 `none`，26.x 为 `flush`，1.15.x 为 smart preflush）。

## 2. 当前同步策略与行为

### 2.1 贴图上传家族 8 入口与 `MEOW_GUARD_SYNC`

- 包裹入口（8 个）：`glTexImage2D` / `glTexImage1D` / `glTexImage3D` / `glTexSubImage1D` / `glTexSubImage3D` / `glCompressedTexImage2D` / `glCompressedTexSubImage2D` / `glTexSubImage2D`。
- 仅在 `GALLIUM_THREAD=1` 时生效；glthread 关时 guard 是薄转发（行为等同透传）。
- `MEOW_GUARD_SYNC`（默认**按 MC 版本自动**，见 §2.2）：
  - `none`：纯透传（守卫退化为纯透传、glthread 照开）；
  - `flush`：**quads 版本** = smart preflush（draw 后首次上传前 `glFlush` 一次；连续上传不重复 flush）；**非 quads 路径** = 每次上传后 `glFlush`；
  - `finish`：每次上传后 `glFinish`（最稳、stall）。
- 用户「额外渲染环境变量」拼在启动器注入之后 ⇒ 用户 `MEOW_GUARD_SYNC=...` 优先（要强制同步写 `MEOW_GUARD_SYNC=flush`）。
- **运行期自证**：首次实际执行同步时 guard 打一次 `guard: first texture-upload sync executed (<mode>)`（flush / finish / smart-preflush），证明 wrapper 不只是被解析、且同步真的发生（2026-12-25 增加）。**已由 26.4.1/26.4/26.3 OpenGLv4 日志确认出现 `(flush)`**。

### 2.2 版本表（`RendererPolicy.guardNeedsSync` / `guardSync`）

| MC 版本（走 OpenGLv4 时） | `MEOW_GUARD_SYNC` |
|---|---|
| 1.15.x | `flush` → smart preflush |
| 1.16.x、1.17–1.21.x | `none`（注入）；仅当用户清掉该 env 时 guard 自身默认 `flush`（本轮不触发） |
| 1.14 / 其它 legacy、26.x、认不出 | `flush`（每次上传后） |

- 依据：1.15 裸 Fabric 默认 `none` 时方块/动物图集贴图大面积错乱；每上传一次 flush 画面正常但 ~10 FPS；smart preflush 后 **76 FPS 正常**。
- 1.16.x 的 `none` 来自 GLv4 实测样本（1.16.5，环境带 Sodium/其它 mod）：~1130 次/秒动画纹理上传，同步会占去约 65% 帧时间；**裸 vanilla 1.16.x 的边界见 `已知限制与待解.md` §C22**（若复现错贴图，把版本表 `guardSync` 改为 `flush`）。
- 1.21.10 主菜单 ~2800 次/秒小图上传 ⇒ 每次 `glFlush` 会拖垮帧时间，故 1.17–1.21.x 取 `none`。
- 1.15.x 与 1.16.x 共用 GLv4 compat/QUADS 路径，同步策略按版本表分开（`LEGACY_GLV4_COMPAT_VERSIONS = [{1.15, guardSync:'flush'}, {1.16, guardSync:'none'}]`）；1.14 及更早因 display list 模型 guard 够不到而排除。

### 2.3 `MEOW_GL_QUADS` 与 smart preflush 的 draw 追踪

- **legacy GLv4 的 `GL_QUADS` 兼容**：把安全范围内的 `glDrawArrays(GL_QUADS)` / `glMultiDrawArrays(GL_QUADS)` / `glMultiDrawArraysIndirect(GL_QUADS)` 转为按 Mesa Zink 激发顶点约定的 `GL_TRIANGLES` 索引绘制（静态 GPU EBO + 脏跟踪）；仅对 **ARM64 OHOS + 1.15.x/1.16.x + `openglv4` + `compat`** 自动注入 `MEOW_GL_QUADS=1`；用户可 `MEOW_GL_QUADS=0` 关闭（只识别布尔 `1`；`1.16`/`1.16.5` 不识别，guard 打 WARN 按关闭）。1.15 上 `=0` 会同时退回每上传一次 flush（~10 FPS）且 raw QUADS 错绘回来，不是调优项。机制见 [`1.16.5-QUADS与Sodium-修复.md`](../render/gl-common/1.16.5-QUADS与Sodium-修复.md)、配方见主仓 `tools/glv4/quads-test/README.md`。
- **smart preflush 的 draw 追踪**：`quads_draw` / `quads_multi_draw_arrays` / `quads_multi_draw_arrays_indirect` 置 `quads_draw_dirty`；另对 `glBegin/glEnd`、`glCallList(s)`、`glDrawElements*`、`glDrawRangeElements*`、`glDrawArraysInstanced`、`glDrawElementsInstanced`、`glDrawArraysIndirect`、`glDrawElementsIndirect`、`glMultiDrawElements*` 做"仅置 dirty + 透传"包装。极端 `glRect/glEval/glDrawPixels` 未跟踪（fallback：每实例 GL4ES / `GALLIUM_THREAD=0` / `ZINK_DEBUG=norp`）。
- guard resolver 先 `quads_wrap` 再判 unwrapped 日志；已包装入口不误报。

### 2.4 逐实例「线程化渲染」与覆盖关系

- 入口 = 「编辑版本 → 线程化渲染」**Toggle（默认开）**；高级选项无全局开关。落盘：`<gameRoot>/versions/<id>/.hmmcraft/instance-settings.json` 的 `hmmcraftGlThreadEnabled`（只写显式 false 才落键；未写 = 开）。
- 启动时 `GameLauncher` 取 `instance.glThreadEnabled && renderer.env ∈ {openglv4, gl4es}` ⇒ 在额外渲染 env **之前**拼 `GALLIUM_THREAD=1|0`；用户 env 可覆盖。
- **桌面 GL 与 GL4ES 后端都生效**（GL4ES 的 GLES 后端也是 Mesa：`libGLESv3.so` → `libgallium-25.0.1.so` → Zink → Vulkan → Maleoon）；其它后端灰化提示，仍允许编辑/存值，只是启动时不生效（非这两个后端时开关不参与）。
- **GL guard 只挂桌面 GL 路径**；GL4ES 路径无 guard（边界见 §3）。
- 注入顺序（低 → 高）：桥内固定默认（含 `GALLIUM_THREAD=0` 基值）→ 逐实例设置派生行（`GALLIUM_THREAD=1/0`、`MEOW_GUARD_SYNC=none`（1.16.x/1.17–1.21.x 自动；1.15.x 不注入 → 默认 flush）、`MEOW_GL_QUADS=1`、`MEOW_MASK_EXTENSIONS` 等）→ 「额外渲染环境变量」→ **GL guard 失效安全**（代码级，最后；见 §2.5）。完整表见 `运行时环境变量.md` §1.2。

### 2.5 失效安全、自证与回滚

- **失效安全（guard 未武装 ⇒ 强制关 glthread）**：
  - guard 导出 `meow_glguard_armed()`；未武装时 guard 自身 `setenv("GALLIUM_THREAD","0")`（constructor 在桥 pre-dlopen 时执行，晚于 env 设置、早于 Mesa screen init）。
  - 桥兜底：pre-dlopen 后若 `MEOWCRAFT_RENDERER=openglv4` 且 glthread 开、而渲染器不是已武装的 guard ⇒ 强制 `GALLIUM_THREAD=0`。
- **自证**：初始化行打出每个被包入口的解析指针（`tex=… tex1d=… tex3d=… sub1d=… sub3d=… comp2d=…`），可确认设备上运行的守卫版本；quads 路径 `guardSync` 日志打 `flush(smart)`。
- **回滚阶梯**：① 关该版本「线程化渲染」（`GALLIUM_THREAD=0`，彻底绕开 tc）；或每实例选 GL4ES（1.15/1.16 上同时绕开 QUADS/GLv4 兼容层）；② 「额外渲染环境变量」写 `MEOW_GUARD_SYNC=flush`；③ 代码级 `RENDERER_LIB` 指回 `RENDERER_LIB_REAL_GL` 丢掉 QUADS 兼容层，**不推荐**用于 legacy compat。

### 2.6 未包装热路径点名与诊断

- 14 个**故意不包**的热路径入口：`glBufferData` / `glBufferSubData` / `glNamedBufferData` / `glNamedBufferSubData` / `glMapBuffer` / `glMapBufferRange` / `glUnmapBuffer` / `glReadPixels` / `glDrawArrays` / `glDrawElements` / `glVertexPointer` / `glTexCoordPointer` / `glNormalPointer` / `glColorPointer`。
- 首次被解析时各打一行：`guard: unwrapped client-memory entry used: <name> (not covered by the texture-sync guard)`；先 `quads_wrap`，已由 quads 包装的入口（如 `glDrawArrays`/`glDrawElements`）不报；该日志仅报告未包装热路径，不等同"同款后置同步候选"。
- 贴图错乱排查（1.15.x / 1.16.x）：先确认当前同步模式（1.15.x 应为 `guardSync=flush(smart)` + `MEOW_GL_QUADS=1`；1.16.x 默认 `none`），再查是否发生**未跟踪 draw**（`glRect/glEval/glDrawPixels` 等极端入口，或新 mod 的 draw 入口）；fallback = 每实例 GL4ES / `GALLIUM_THREAD=0` / `ZINK_DEBUG=norp`。

### 2.7 shader-source 编译期兼容（Iris centerDepth / Chocapic decode / GL_EXT_gpu_shader4）

- **位置**：`libs/meowcraftlib/src/main/cpp/meowcraftbridge/meowglshader.c`（纯 C，无 OHOS/GL 依赖；宿主回归见主仓 `tools/glv4/shader-rewrite-test/`）；`meowglguard.c` 的 `glShaderSource` wrapper 只负责 `count==1` 取源、调用改写、打一次性日志与转发。
- **兼容 #1（`MEOW_FIX_SCALAR_FRAG_OUT`）**：Iris 1.4.5 `centerDepth.fsh` 在 1.16.5 + GLv4 下为 `#version 150 compatibility` + `out float outputColor;` + `GL_R32F`；毕昇编译器在该标量输出形态上确定性 SIGSEGV。改写把声明提升为 `out vec4 outputColor;`、赋值改 `vec4(mix(...),0.0,0.0,1.0)`（R32F 只取 R 分量，多余分量由 GL 丢弃）。仅匹配该精确源码形态（含 `uniform sampler2D altDepth;`），不匹配 1.17+ 的 `out float iris_fragColor`；`len < 4096`。
- **兼容 #2（`MEOW_FIX_NAN_DECODE`）**：Chocapic13 系 `gbuffers_hand` 把 `gnormal` 写成 `(0,0,0)` 哨兵；`composite3` 的 Spheremap `decode(normal.xy)` 对 `(0,0)` 得 `f=8`、`sqrt(1-f/4)=NaN`，依赖 `dot(normal,normal) > 0.0` 为 false 跳过反射；毕昇把该单次有序比较误编译为 NaN 时 true，反射分支把 NaN 混入手部 → 纯黑。改写仅在**返回 `vec3`** 的函数中，于 `float f = dot(fenc, fenc);` 后插入 `if (f > 4.0) return vec3(0.0);`；匹配跳过注释、支持同 shader 多处匹配；非 `vec3` 返回、内层 block、远离的 `n.xy` 不匹配；`len >= 64 && len < 512 KiB`。
- **兼容 #3（`MEOW_FIX_EXT_GPU_SHADER4`，A11-GLv4）**：Compatibility 上下文的 `#version 110/120` 源中，出现 `flat`/`noperspective varying`，或未被本 shader 自行定义的 `GL_EXT_gpu_shader4` 纹理内置函数（主仓 `meowglshader.c` 表列 109 个：texelFetch/textureSize/Array/Rect/Shadow/Grad/Offset 族，以及该扩展解除 fragment 阶段限制的 11 个 `texture*Lod`；不含 ARB 后缀/core 名）时，在 `#version` 后注入 `#extension GL_EXT_gpu_shader4 : enable`。仅为 `#version` 之后没有其它预处理指令的源改写（Iris 1.4.5 经 Jcpp 后只剩 `#version`/`#extension`/`#pragma`）；`flat`/`noperspective` 作为标识符、已定义同名函数/原型、成员访问、注释与 `#version>=130`/ES 保守跳过。
- **共同边界**：只挂 GLv4（`libmeowglguard.so` 只作为 openglv4 的 `-Dorg.lwjgl.opengl.libname`）；GL4ES/Vulkan 不经过；只包核心名 `glShaderSource` 且 `count==1`；启动期读 env（需重启）；默认开，`MEOW_FIX_*=0` 可逐项关；`=0/1` 以外值 WARN 并按默认开。日志各一次：`guard: promoted Iris centerDepth scalar ...` / `guard: guarded Spheremap decode(enc) ...` / `guard: injected GL_EXT_gpu_shader4 ...`；初始化另打 `guard: shader workarounds scalar=... nan=... gpu4ext=... glShaderSource=...`。
- **不是通用兼容层**：只覆盖上述三类症状（A12 另属 SNORM RT 修补）；其它 BiSheng 误编译、其它 `GL_EXT_gpu_shader4` 未列入的名字（ARB 后缀、核心名、整数 sampler 重载）、GL4ES 的 Iris 1.4.5 `centerDepth`/`Buffer blending` 均不在覆盖内。宿主测试见主仓 `tools/glv4/shader-rewrite-test/`（543 checks）；当前验收状态见 `现状基线.md` §5 第 42、43、47 条 / `已知限制与待解.md` A11、A12。

### 2.8 GLv4 清屏跳过 / 延迟合并 / 默认帧缓冲失效（活跃光影包下 skip+defer 默认开；其余实验档）

- **开关与默认**：`MEOW_GL_PERF_DEFAULT`（默认 0；启动器仅在 legacy GLv4 compat 且实例配置启用 Iris 光影包、所选包存在于 `<gameDir>/shaderpacks/` 时注入 1；启发式，不验证 Iris 真加载，共享非隔离 gameDir 可能跨实例命中）、`MEOW_SKIP_REDUNDANT_CLEAR`（未设时仅在 `QUADS && MEOW_GL_PERF_DEFAULT=1` 默认开；显式 `=0` 关）、`MEOW_DEFER_CLEAR`（未设跟随 skip，要求 skip=1；显式 `=0` 关）、`MEOW_FBO0_INVALIDATE`（默认 0）、`MEOW_TBDR_INVALIDATE`（默认 0）、`MEOW_GL_PROFILE`（默认 0）、`MEOW_GL_QUADS_PROG`/`MEOW_OPT_ZERO_WEIGHT`（默认 0）；全部走「额外渲染环境变量」，启动期读一次。清屏/FBO 项依赖 **QUADS 实际启用**；quads 未启用时默认静默关，显式 opt-in 才 WARN 并忽略。`MEOW_SKIP_CLEAR_STATS` 只打统计。原 PR 默认开 skip/defer/FBO0+`QUADS_PROG`；`1a496ac` 全部收紧；本轮按“最高性能安全默认”只把实测有收益的 skip+defer 在活跃光影包实例上默认开，原版/无光影保持不启用（vanilla 实测 `skipped=0`，强行开启会增加开销）。
- **机制**：`meowglperf.h` 按纹理/FBO/drawBuffer 追踪洁净状态（上次清屏 RGBA 位模式）与挂起清屏；`glClear(COLOR)` 只有在离屏 FBO、无 scissor、全 colorMask、非 rasterizer discard、无 image 绑定且 drawBuffer 全部颜色纹理洁净同色时才跳过/延迟；延迟清屏在首次写入/采样/Blit/ReadPixels/CopyTex/改绑/删除/`glClearBuffer*` 前兑现，兑现时保存并临时关闭 scissor、rasterizer discard 与恢复 colorMask，按记录的 `GL_DRAW_BUFFERi` 真 slot（含 `GL_NONE` 空洞）补清。drawBuffer 映射变化前先兑现挂起项；`glColorMaski` 或 `glBindImageTexture` 一旦出现，先兑现 pending 并在本进程后续保持停用（跨 sync/context 粘性）。FBO 附件变更：**颜色附件**前兑现全部 pending/标 unsafe；**depth/stencil 附件**变更前只兑现该 FBO（draw/read/named 对应 FBO）的 pending（review4 P2-1），其他 FBO 的 pending 保留、不误标 unsafe；generic `glFramebufferTexture`/`glNamedFramebufferTexture` 依据 `glBindTexture` 观察到的 target 判定（仅 `GL_TEXTURE_2D`+level0 安全；3D/array/cube/未知 target 标 unsafe 但仍记录 `color_tex` 让 draw 标脏）；`glFramebufferTextureLayer`/named layer 一律 unsafe。**删除 `glDeleteTextures` / `glDeleteRenderbuffers` 前兑现全部 pending**（冷路径；覆盖“删除已挂载 depth/stencil 对象使 FBO 不完整”的 P2-1 残余路径）。
- **默认帧缓冲失效**：`MEOW_FBO0_INVALIDATE=1` 时仅对默认 FBO 的首个满足条件的 4 顶点全屏无混合写发出 `glInvalidateFramebuffer(GL_COLOR)`；现已覆盖所有被 guard 包装的 draw 入口及颜色 `glClearBuffer*`/`glBlitFramebuffer` 的 `fbo_drawn` 记录，仍需满足 viewport 原点/尺寸启发式，不检查 shader discard、stencil/conditional render 等。目标场景 `fbo0_inv hits=0`，无失效收益证据；**默认关**。
- **边界**：状态机只追踪经过 guard 的 GL 调用；观察到 `glNewList`（含 `GL_COMPILE_AND_EXECUTE`）时先兑现 pending 并永久停用本进程优化（一次性 WARN）；检测到**当前线程**的 `eglGetCurrentContext()` 指针变化（含变为 NULL）时一次性 WARN 并永久停用 skip/defer/FBO0/TBDR/profile，清空跟踪数组并丢弃旧 pending；跨线程各自使用不同 context、旧 context 销毁后新 context 复用同一指针地址不会触发（与 `quads_tls` 裸指针键控同源）；`ctx==NULL` 视为切换（瞬时 NULL 会永久停用，需重启恢复）。sRGB/dither/conditional render、部分 DSA/compression/EGLImage、compute 服务端写、`glPopAttrib` 后新 FBO track 的 unsafe 语义、挂载状态下 `glRenderbufferStorage`/depth 纹理 realloc、未包装 attach（`glFramebufferTexture1D/3D/2DMultisample`/`glFramebufferParameteri`）、1D/3D/compressed/DSA 上传未调用 `perf_note_tex_upload` 等未全量覆盖；`MEOW_TBDR_INVALIDATE` 的“全屏”判定同样是启发式。skip/defer 在活跃光影包下默认开启但仍**不宣称严格等价**；FBO0/TBDR/`QUADS_PROG`/`ZERO_WEIGHT` 默认关；需配合 `MEOW_SKIP_CLEAR_STATS=1`/`MEOW_GL_PROFILE` 与实机 A/B 使用。曾试验“回到 FBO0 时 flush 全部 pending”以缩小多 context 窗口，但把 `merged=360` 降到 `60`、`flushed=120` 升到 `420`，牺牲 defer 收益，已撤回。
- **本轮实机（2026-12-28，拥有者授权 / agent 执行；2in1/Maleoon 916）**：1.16.5+GLv4+BSL v10.1.10（58 mods；opt-in 阶段夜间 A/B）：基线 skip/defer 关 `gpu_prof` total 中位 21.62 ms / `clr` 3.49 ms（18 calls/f），skip-only 19.84 / 1.48（7 calls/f），skip+defer 19.48 / 0.60（4 calls/f）；世界内计数 `skipped=1380 executed=480 defer=480 merged=360 flushed=120`，FPS HUD avg 18→19（仅参考）；`QUADS_PROG=1` 无收益、`TBDR=1` `hits=540/120f` 但无 clear/total 改善、FBO0 `hits=0`。活跃光影包门控后运行（`hilog-gated-bsl.txt`）：`GameLauncher perfDefault=on`、`perf module skip_clear=1 defer_clear=1`、计数仍 1380/480/480/360/120、无 context-switch/shader 错误；最终构建复测（`hilog-gated-final-bsl.txt`、`hilog-gated2-final-bsl.txt`）同样 `perfDefault=on`、计数不变、无 context-switch/shader 错误；还原默认包 Complementary 冒烟（`hilog-comp-base.txt`、`hilog-gated-comp-final.txt`）门控开启、skip 900/480/360/120、无 shader 错误、画面正常（profile 下基线 FPS HUD 6 / 默认 7，仅参考）。测试后配置与 1.16 世界时间已还原。1.16 vanilla（无 mods/无光影）时间重置 6000 的单轮同场景 A/B：基线 total 4.305 ms / `clr` 0.235 ms / 120f 墙钟 1.460 s；强行默认开启 5.10 / 0.41 / 1.639 s；仅 skip 4.77 / 0.29 / 1.543 s（vanilla `skipped=0`）⇒ 原版必须门控。门控后 vanilla（`hilog-gated-vanilla116.txt`）：`perfDefault=off`、额外 env 仅 `MEOW_GL_QUADS=1`、`perf module skip_clear=0 defer_clear=0`；无 profile 运行时（`hilog-gated-vanilla116-default-clean.txt`）无 `perf module`、无 `gpu_prof`。1.15 vanilla 旧构建确认 `skipped=0`、画面正常；门控同样不注入（无 iris.properties）。**未做**受控三轮交替 A/B/长跑、1.15 带光影、1.17.1/1.19.4 默认档复跑（不启用 QUADS）、TBDR mode 2、`MEOW_OPT_ZERO_WEIGHT` 实机；Bliss v2.1.2 仍因上游 `entityId` 缺失失败；启动期 `SIGSEGV@0x8` 为既有 JIT/JVM 良性 cppcrash。详细数据/表格见 [`research-default-on.md`](../../../stuffs/prs/pr-12/research-default-on.md) 与 [`review5-default-on.md`](../../../stuffs/prs/pr-12/review5-default-on.md)。
- **验证**：宿主状态机回归见主仓 `tools/glv4/perf-test/`（默认/门控/opt-out、first-context、scissor/colorMask 恢复、drawBuffer slot、colorMaski/image 关闭、FBO 附件/read-target/popAttrib/采样器数组/display-list/clearBuffer/blit/FBO0 计数、noncolor 同 FBO flush/异 FBO 保留、generic/named 附件、delete texture/RB、21 个 context-switch 首调入口（含 clear/bind-fbo/delete-rbs/mipmap/copyTex/popAttrib/display-list）、draw-first/NULL 停用、uninit-ctx FBO0/TBDR guard；**21 init + 62 runtime process runs，83 processes / 6141 checks × 2 builds（12282 total）**，`--sanitize` 6141 PASS；突变验证覆盖同 FBO flush、flush-all、context-switch disable、named sync、draw sync、clear/bind-fbo/delete-rbs sync、删除前 flush、`ctx==NULL` guard）；review4 判 approve（收尾默认关闭/opt-in，残余 P2 在册，见 [`review4-perf.md`](../../../stuffs/prs/pr-12/review4-perf.md)）；review5 首轮 needs changes（P1 vanilla 证据、P2-1 删除残余、context-switch 作用域/测试、文档数字），本轮按门控/删除/测试/文档修正后 review6 **approve（P0=0/P1=0，剩余 P2 非阻塞：门控启发式/共享 gameDir、非 BSL/1.15 带光影覆盖、证据窗口、少量首调/launcher 自动化缺口、日志小项）**；完整验收状态见 `现状基线.md` §5 第 48 条与 [`research-default-on.md`](../../../stuffs/prs/pr-12/research-default-on.md)。

## 3. 限制与边界

- **GL4ES 路径无 guard**：GL4ES 路径的 glthread 崩溃面未加保护（`GALLIUM_THREAD` 对 GL4ES 也生效）；1.16 GL4ES、1.16.5 GL4ES + Sodium 0.2.0 见 `现状基线.md` §5 第 16、39 条；其余 FPE/legacy 子路径与长局稳定性见 `已知限制与待解.md` §C9 / §C10。若收窄：`instance.glThreadEnabled && (!gl4es || !guardNeedsSync(mcVersion))`（登记项，当前不改）。
- **legacy GLv4 的覆盖面**：版本表只含 1.15.x / 1.16.x；1.15.1 / 1.15.2 与 1.16.1–1.16.4 未单独动态验证；1.16 裸 vanilla 边界见 `已知限制与待解.md` §C22。GS/TS 程序、`GL_PRIMITIVES_GENERATED` 等图元计数查询、非 Mesa 驱动、`quads_tls` 以裸 `EGLContext*` 键控（地址复用）、绕过 guard 的原生 JNI dirty 漏检均不在覆盖内；`quads_draw_dirty` 为单 context 线程假设下的全局 int。
- **shader-source 兼容的边界**：只覆盖 Iris 1.4.5 `centerDepth.fsh`、`vec3` Spheremap decode 与 A11 的 legacy `GL_EXT_gpu_shader4` 明确表项；其它 Iris 版本、其它 pack 的 BiSheng 误编译、未列入的内置名、GL4ES 路径、A12 SNORM FBO 不在内；匹配为词法启发式，不解析完整 GLSL。**实机验收**：1.16.5/1.17.1 + Chocapic 修复、1.19.4 Chocapic/BSL 回归通过（`现状基线` §5 第 42 条）；1.16.5 + BSL 于 2026-12-28 复验正常；Bliss v2.1.2 完整管线仍受上游 `gbuffers_entities_translucent.vsh` 缺 `uniform int entityId` 阻挡（非扩展注入），见 §5 第 43、47 条。
- **原 26.3 SDL/GL 的 glthread drain 缺 `glFinish` 兜底（§C21）经 2026-12-25 复核不成立**：`libGLv4.so` 本身导出 `glFinish`，SDL 可以在同一 handle 上 `dlsym` 解析；当前 26.3/26.4 的 openglv4 路径已经有 guard resolver / SDL dlsym。保留本段作历史记录，当前无待修项。
- **同步模式集合**：仅 `none` / `flush` / `finish`；`copy`（拷贝 + fence）不在实现内。
- **glthread 代价**：增加输入 / present 延迟（逐版本开关的权衡点）；`GALLIUM_THREAD` 为启动期开关，非逐帧调优。
- 验收状态与完整索引：`现状基线.md` §5 第 16、39 条；`已知限制与待解.md` §C9 / §C10 / §C21 / §C22。

## 4. 相关

- [`渲染链-结论.md`](../render/gl-common/渲染链-结论.md)（GL / Vulkan 两条渲染链）；[`1.16.5-QUADS与Sodium-修复.md`](../render/gl-common/1.16.5-QUADS与Sodium-修复.md)（QUADS 兼容与 Sodium 修复）；[`MC26.x渲染栈-差异分析.md`（归档）](../../90-archive/analysis/render/MC26.x渲染栈-差异分析.md)（26.x 差异与崩溃放大器）。
- [`运行时环境变量.md`](../../00-current/运行时环境变量.md)（`GALLIUM_THREAD` / `MEOW_GUARD_SYNC` / `MEOW_GL_QUADS` / `MEOW_FIX_SCALAR_FRAG_OUT` / `MEOW_FIX_NAN_DECODE` / `MEOW_BT`）。
- [`现状基线.md`](../../00-current/现状基线.md) §5 第 16、35、39、42 条；[`已知限制与待解.md`](../../00-current/已知限制与待解.md) §C9 / §C10 / §C21 / §C22。
- 分析/证据归档：[`glthread崩溃-Bug报告.md`](../../90-archive/analysis/perf/glthread崩溃-Bug报告.md)、[`glthread-GL-guard-方案.md`](../../90-archive/analysis/perf/glthread-GL-guard-方案.md)。
