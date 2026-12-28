# LWJGL2 legacy 自编（MC 1.6.x–1.12.2）

> 范围：legacy LWJGL2（`org.lwjgl.*`，MC 1.6.x–1.12.2）的 OHOS native **`liblwjgl.so`**；只编 native，MC 的 `lwjgl-2.9.x.jar` 不改。
> 权威：名称/状态/验收见 [`现状基线.md`](../../00-current/现状基线.md) §5 第 9、20、49 条；版本窗口见 [`版本支持边界.md`](../../00-current/版本支持边界.md)。工具/操作与复现见主仓 `tools/lwjgl2/README.md`。
> 分析背景（归档，非当前事实）：[`LWJGL2-legacy适配-复盘.md`](../../90-archive/analysis/lwjgl/LWJGL2-legacy适配-复盘.md)。

## 0. 关键事实

- 产物 **`liblwjgl.so`**（aarch64 上 `org.lwjgl.Sys.loadLibrary("lwjgl")` 只找 `liblwjgl.so`，不找 `liblwjgl64.so`）；随包到 `meowlwjgls/libs/arm64-v8a/`，`natives.manifest` tag `common`。
- **JNI_VERSION=19** 跨 2.9.0–2.9.4（含 nightly）一致，JNI 符号名跨代稳定 ⇒ 一份 native 服务 MC 1.6.x–1.12.2（1.6.x/1.7.10 = 2.9.0/2.9.1；1.8.9/1.12.2 = 2.9.2/2.9.4）。
- 上游源码 `ref/lwjgl` 独立 clone，钉在 `2df01dd7`（`lwjgl2.9.3-19-g2df01dd7`）；唯一源码补丁 `tools/lwjgl2/patches/0001-generator-filer-bypass.patch`（JDK9+ `JavacFiler` 绕行），并在 `.gitignore` 加 `/bin-meow`、`/src/hdrs-meow`（`src/generated`、`src/native/generated` 是上游本来忽略的）。
- **生成代码不在库**：`src/native/generated/opengl/*.c` 与 JNI 头必须构建前由 generator 产出。
- `isLegacyLwjgl()` 按 `org.lwjgl.lwjgl:` 前缀（并遵守 rules）识别 legacy；启动走 `minecraftArguments` + 自补 `-cp`；`org.lwjgl.util.Debug` **默认不设**（LWJGL2 缺省 false；启动器不显式注入；不要补固定 `=false`——会覆盖排障 `=true`；legacy 不得设 `true`，见 §3）；GL 走自编 `libgl4es.so`（默认 `gl4es`）。

## 1. 构建链

### 1.1 生成源码（`generate_sources.sh`，人跑，只需 JDK）

- 纯 `javac` 驱动注解处理器生成 Java/C + `javac -h` 出头；**绕过** Ant / JDK8 / javah；完整复刻上游 `generate-all` 的 8 个处理器（openal / opengl / opengl-capabilities / opengl-references / opengles / opengles-capabilities / opencl / opencl-capabilities）与 `build.xml` 的固定类清单。必须全 8 步：Java 侧互引闭包（如 `ContextGL` 引用 opencl 共享类、`LinuxDisplay` 引用 opengles 类、`GLContext` 需要 `ContextCapabilities`）。
- `generate_sources.sh --src <lwjgl2 源码树>` 产出：`generated/{opengl:157,openal:3,opengles:47,opencl:15}/*.c`、472 Java、25 JNI 头（`src/hdrs-meow/`）。
- 头生成三条约束：`-sourcepath "$JAVA:$GENJ"` 以源码为准（树内预编译 `eclipse-update` jar 过旧）；`-cp "$BIN:$SRC/libs/jinput.jar"`（`input.Display → Controllers` 需要 JInput）；`-XDshould-stop.ifError=GENERATE`（被牵连的无关源报错也走到 generate 并出头）。
- `input.Keyboard`/`Pbuffer` 无 native（不产生头）；键盘/鼠标 native 在 `opengl.Linux{Keyboard,Mouse,Event}`；Sys native 在 `DefaultSysImplementation`（`LinuxSysImplementation extends J2SESysImplementation`，自身无 native；JNI_VERSION=19 与之对齐）。

### 1.2 构建 native（`build_lwjgl2_meow.sh`，agent 可跑）

- 官方 `build.xml` / `platform_build/linux_ant` 不适用于 OHOS：`uname -m` 在 aarch64 落到 32 位分支，且链 X11/Xcursor/Xrandr/Xxf86vm/jawt；自写最小构建（直驱 OHOS clang）。
- 源集 = 上游源集减去 X11/GLX/AWT/OpenCL，加 `src-ohos/*`。
- 编译：`-D__MUSL__ -O2 -fPIC -std=c99 -pthread -Wall -Wunused -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=0 -D_GNU_SOURCE -D_FILE_OFFSET_BITS=64` + include（jni / hdrs-meow / common / common-opengl / common-KHR / common-CL / meowcraftbridge）。
- 链接：`-shared -fuse-ld=lld -z noexecstack -O2 -pthread -Wl,--no-undefined -lml -lpthread`；**不含** `-lEGL -lGLESv3 -lnative_window`（EGL/GLES/窗口全在 `libmeowcraftbridge.so`，经 `dlsym(RTLD_DEFAULT)` 调用）；去掉上游 GLX 形状 `lwjgl.map`（无 version-script）。
- **Stage 2（`--with-display`）为可用 native 的必要条件**：178 TU / 导出 **2287**（GL 2262 / OpenAL 20；`Linux*` 121 全导出）/ `DT_NEEDED=libc.so` / `.note.ohos.ident` 在 / strip 后约 320 KB。默认 Stage 1（174 TU，2166 导出）无窗口/输入，不可出货。
- 构建脚本内含可失败断言：逐符号 `require_sym`、计数下限（opengl ≥2000、openal ≥20）、禁 X11/jawt `DT_NEEDED`、`.note.ohos`；缺生成物明确报错；拒含空格路径；`--build` 指向 `$SRC`/`/` 即拒绝。
- 随包：`tools/lwjgl/install_natives.sh --native liblwjgl.so=<out>`（tag `common`）→ 清模块 build（hvigor 不追踪 `libs/` 增删）→ 构建（当前 3 包：`devecocli build --modules entry meowjre meowjrelegacy`；部署顺序见 [`构建安装与设备.md`](../../50-engineering/构建安装与设备.md)。
- 可复现性：`verify_reproducible.sh --src <lwjgl2 源码树> --sdk-native <sdk> [--with-generator]`；A 段 = native 3 次干净重建 + `cmp` + 不嵌绝对路径断言；B 段 = 重跑 generator 后 `diff -r`。`liblwjgl.so` 不嵌绝对路径/时间戳，同 tag + 同 SDK + 同源码路径下可复现；当前随包件哈希/大小见 [`assets-digests.txt`](../../30-supply-chain/assets-digests.txt)。判定口径见 [`可复现性标准.md`](../../50-engineering/可复现性标准.md)。

## 2. native 复用与重写

- **复用**：`src/native/common/*.c`、`src/native/common/opengl/*`、`src/native/common/org_lwjgl_openal_*`、`linux/linux_al.c`（通用 dlopen 加载器）、`generated/{opengl,openal}/*.c`（只 `#include "extgl.h"` + `<jni.h>`，不需要 javah 头）。**排除**：OpenCL、AWT（`AWTSurfaceLock.c`）、整层 X11/GLX。**OpenAL 复用并 dlopen 自编 `libopenal.so`**。
- **重写（`src-ohos/`）**：
  - `meow_port.h`：共享私有头 —— 状态块采用（`MEOWCRAFT_ENVIRON` hex 指针；`meowcraftbridge_environ.h`，ABI 0x27228）、bridge thunk（`dlsym(RTLD_DEFAULT)`）、`MeowPortEvent`、GLFW→X11 KeySym 表。
  - `meow_extgl.c`：GL 取址 → `eglGetProcAddress` + `dlsym` 指向 gl4es（默认 `libgl4es.so`；`MEOW_LWJGL2_GL` 可覆盖）；`glXGetProcAddressARB` 返回 gl4es 自己的每个 `gl*` 符号。
  - `meow_sys.c`：`getJNIVersion=19` / `getPointerSize` / `setDebug`。
  - `meow_display.c`：`LinuxDisplay` 55 + `PeerInfo`/`DisplayPeerInfo`/`PbufferPeerInfo`/`Canvas`。
  - `meow_context.c`：`LinuxContextImplementation` 9 + 每帧镜像（全屏/指针锁）；EGL+OHNativeWindow；共享上下文槽位。
  - `meow_input.c`：`LinuxEvent` 27 + `Keyboard` 16 + `Mouse` 6（含事件合成）。
  - `meow_cursor.c`：光标 6。
- 桥入口（`dlsym(RTLD_DEFAULT)`；`libmeowcraftbridge.so` 由 `meowjrebridge` 以 `RTLD_GLOBAL` 预载）：`meowMakeCurrent(void*)`、`meowSwapBuffers()`、`meowSwapInterval(int)`、`meowGetCurrentContext()`、`meowSetFullscreenRequest(want,x,y,w,h)`、`meowGetGrabbing()`，以及共享上下文族（§3）。
- **EGL/gl4es 顺序**：桥 `meowMakeCurrent` → `egl_bind`/`egl_ensure_context`（gl4es 模式走 GLES2 分支）→ `eglMakeCurrent` → `meowSwapInterval(0)` → **最后** `gl4es_init_once()`（`set_getmainfbsize` 回调、`set_getprocaddress`、`initialize_gl4es()`）→ 任何 GL 调用必须在其后（`nMakeCurrent` 位于 `GLContext.useContext` 之前）。
- **输入环**：`liblwjgl.so` 是输入环的**唯一消费者**（绝不调用 `meowStartPumping/PumpEvents/StopPumping`，那是 GLFW/SDL 泵）；键/钮/滚轮/字符进环（`MEOW_EV_*`），指针走最新值槽；桥的指针过滤在 `grabbing` 时抑制绝对坐标、改用增量（`input_bridge.c`）。**唯一运行的游戏进程**（`:game`），不与 SDL 路径争用。

## 3. 与 LWJGL2 Java 侧的硬契约（改 native 前必读）

| 主题 | 契约 |
|---|---|
| 事件布局 | 自定义 `MeowPortEvent`，不必模仿 Xlib ABI（Java 只经我们的 accessor 访问） |
| 坐标 | native 给**原始左上原点**；Java 自己翻（`LinuxMouse.transformY`）—— native 不要再翻 Y |
| 事件泵 | `LinuxDisplay.processEvents`：事件先 `mouse.filterEvent`/`keyboard.filterEvent` 再 display switch；`close_requested` 只由 `ClientMessage`(format 32, data0==delete_atom) 置位 |
| 焦点 | `isActive() = focused \|\| isLegacyFullscreen()`；`focused` 只在 FocusIn 置 true（`checkInput` 对 `parent==null` 早退）⇒ **窗口每次重建后必须补发 FocusIn**（含全屏 destroy+create） |
| 全屏 | 尺寸来自 `createWindow` 的 `mode.getWidth()`；全屏时 resize 通知被抑制（`Display.java:652`）；`initial_mode` 是 `final`（冻结） |
| 启动尺寸 | **首帧有效真实客户区也必须发 `ConfigureNotify`**：MC 启动按 `options.txt` `overrideWidth/Height`（如 640×332）或默认尺寸设 Display；只 latch 不发事件会让 Display 停在旧尺寸，画面只占窗口左下角直到手动 resize。`nNextEvent` 对首次有效真实尺寸发事件（`nPending` 同步计数）⇒ MC 首 tick `Display.wasResized() → resize(w,h)` 采用真实尺寸；不改 `options.txt`、不弹提醒；全屏尺寸仍来自 `DisplayMode`。验收与未验面见 [`现状基线.md`](../../00-current/现状基线.md) §5 第 49 条。 |
| 指针抓取 | `updatePointerGrab()` 全屏也 grab；隐藏光标只在 `shouldGrab()`（`Mouse.isGrabbed`）⇒ 指针锁/隐藏只跟 `Mouse.isGrabbed()`，不跟全屏；`nGrabPointer`/`nUngrabPointer` 不写 `grabbing`（每帧镜像唯一拥有） |
| 上下文销毁 | `releaseContext()` 清 caps 后 `destroy()` 会 `glGetError()` ⇒ native `nIsCurrent` 必须随之变 false（`nReleaseCurrentContext` 清） |
| 尺寸镜像 | 共享块的 `width/height` 归桥所有；native 不写（仅 `≤0` 的初始补齐除外）；写了会触发桥重建 surface → 闪 |
| 字符 | `utf8LookupString(xic, event_ptr, buffer, pos, size)`；`positionBuffer(pos+len)`；桥的 `MeowSendChar` 对一个字符同时推 `MEOW_EV_CHAR_MODS` 与 `MEOW_EV_CHAR`（GLFW/SDL 回调路径约定），**输入环翻译层把紧邻的"另一种、同码点"一条一并消费**（真重复之间必隔 KEY 按下/释放，不会误吞） |
| 键位 | GLFW→X11：可打印 ASCII 32..126 直通（X11 KeySym==ASCII）；F1..F24/KP/修饰键按表；返回 0=KEY_NONE 不会到达游戏 |
| 文本输入整链 | 物理键只发 KEY（`preImeKey`，供按键绑定）；字符只经隐形 IME `onChange → sendImeChars`（单源）；可打印键路径不补发字符。Esc 无条件 `sendImeKey(GLFW_KEY_ESCAPE)`（`cancelImeByEsc` 只去激活）。Tab / F 行由窗口级 native 按键 filter 接管（见 [`输入-总览.md`](../input/输入-总览.md) §2.1） |
| 共享上下文 | `SharedDrawable` → `DrawableGL.createSharedContext()` → `new ContextGL(peer_info, attribs, context)`；`nCreate(peer_handle, attribs, shared_context_handle)`。桥导出 `meowCreateSharedContext(share)` / `meowMakeCurrentFor(window, handle)` / `meowDestroySharedContext(handle)`；每上下文各自 surface（次级 1×1 pbuffer，次级 `meowSwapBuffers` 忽略）；make-current 失败抛 `LWJGLException`；每线程记录当前上下文（`t_current_ctx`）；gl4es 每 EGL 上下文隔离 `glstate`（桥每次成功 `eglMakeCurrent` 后经 `dlsym` 调 `meow_gl4es_bind`）。策略：默认允许（`MEOW_ALLOW_SHARED_CTX` 未设/`1`），`0`/`false` 拒绝；另有硬门 —— per-context hook 三态非 `PRESENT` 时 `meowCreateSharedContext` 无条件拒绝。详见 [`运行时环境变量.md`](../../00-current/运行时环境变量.md) §1 与 [`已知限制与待解.md`](../../00-current/已知限制与待解.md) C11/C13/C15 |
| GL 错误上报 | legacy **默认静默**：`nMakeCurrent` 首次调用时 `setenv("LIBGL_NOERROR","1",1)`（gl4es 只在 `initialize_gl4es()` 读一次，须抢在其前；只影响 legacy，共享桥仍为 LWJGL3/26.x 设 `LIBGL_NOERROR=0`）。深挖 GL 错误时设 `MEOW_LWJGL2_GLERRORS=1` 跳过该设置，MC 的 `########## GL ERROR ##########` 重新出现。代价 = 同时隐藏真正由 `glGetError` 上报的错误 |
| Debug 开关 | 默认不设；LWJGL2 缺省 false；启动器不显式注入；**不要补固定 `=false`**（会覆盖排障 `=true`）；**legacy 不得设 `true`**：`Display.swapBuffers()` 交换前的 `if (LWJGLUtil.DEBUG) drawable.checkGLError()` 会把 gl4es 固定管线模拟留下的良性 GL 错误变成致命 `OpenGLException: Invalid operation (1282)` |
| DirectBuffer | JNI `GetDirectBufferCapacity` 返回**元素数**（不是字节数）；按元素数处理 |
| native 加载时序 | `Sys.<clinit>` 先于 `createImplementation` 载 native（`Sys.java:112`）⇒ native 必须最先可用 |

## 4. 环境开关

- 工具级（`tools/lwjgl2/README.md` §3 为权威，[`运行时环境变量.md`](../../00-current/运行时环境变量.md) §1.3 有指针）：
  - `MEOW_LWJGL2_GL`：覆盖 GL provider（默认 `libgl4es.so`）。
  - `MEOW_LWJGL2_GLERRORS`：设 `1` = 恢复 gl4es 的 GL 错误上报（默认静默，见 §3 GL 错误上报）。
  - `MEOW_LWJGL2_VERBOSE`：设 `1` = 打开 native 的 `fullscreen -> N` / `pointer lock -> N` 状态翻转日志。
- 应用级：`MEOW_ALLOW_SHARED_CTX`（共享上下文开关，默认允许；见 §3 与 `运行时环境变量.md` §1）；legacy 不注入 `org.lwjgl.util.Debug`（默认不设，LWJGL2 缺省 false；见 §3 Debug 开关）；legacy 的 `-Dmeow.screen.w/h`（窗口所在显示器尺寸，优先 `WindowProperties.displayId → getDisplayByIdSync`，回退默认显示器）。

## 5. 已知边界

- **全屏期间显示器尺寸变化不跟随**：`initial_mode` 是 `final`，且 MC 自己的 fullscreen 标志跳过 `Display.wasResized()` 的 resize 检查；与 LWJGL3/SDL 路径不同（后者可跟随）。详见 [`现状基线.md`](../../00-current/现状基线.md) §5 第 20 条 caveat ②。多显示器仅 A 档（按窗口所在显示器取尺寸）；`win.on('displayIdChange')` 实时镜像（B 档）与 JNI 自愈 `current_mode`（C 档）未做。
- **启动尺寸**：契约见 §3；验收与未验面见 [`现状基线.md`](../../00-current/现状基线.md) §5 第 49 条。
- **AWT**：`LinuxSysImplementation` 静态块含 `Toolkit.getDefaultToolkit()`（无 X11 下风险）与 `System.loadLibrary("jawt")`（try/catch 吞）；对策 = `-Djava.awt.headless=true` 或 overlay 影子类替换 `org.lwjgl.LinuxSysImplementation`。当前支持版本不走 AWT 错误路径。
- **1.7.10 主菜单**偶发局部一帧闪（当前接受的已知边界）。
- **共享上下文兜底**：`MEOW_ALLOW_SHARED_CTX=0/false` 或 per-context hook 非 `PRESENT` 时拒绝共享上下文 ⇒ FML 1.7.10 在 `SplashProgress.java:199` 致命（详见 [`已知限制与待解.md`](../../00-current/已知限制与待解.md) C11）。
- **启动期良性 cppcrash 判读**：OHOS 每次启动可能固定产一个 cppcrash（pc 在 JIT rwx 匿名段、现场无 `liblwjgl.so`）；真崩溃判据 = pc 落在对应 so 的 r-x 段并带函数名。`-XX:ErrorFile=` 可写 hs_err；**绝不要**加 `-XX:-UseSignalChaining`（OHOS 预装 SIGSEGV handler → JVM 启动即死）。
- 验收状态与限制登记：[`现状基线.md`](../../00-current/现状基线.md) §5 第 8、9、20、49 条、[`已知限制与待解.md`](../../00-current/已知限制与待解.md) C11。

## 6. 输入与事件契约

### 6.1 事件环消费

- `liblwjgl.so` 经共享输入环消费 `MEOW_EV_*`；消费者唯一；`meow_ring_push` 为多生产者叶锁（窗口级 filter 回调不在 ArkTS 线程上）；`critical_send_key` 在锁外调用。
- 桥在 `grabbing` 时抑制绝对坐标、改走增量；指针最新值槽每帧取一次。

### 6.2 文本输入整链

- 物理键只发 KEY（`preImeKey` 供按键绑定）；字符只经隐形 IME（`onChange → sendImeChars`）单源进入；**可打印键路径不补发字符**（否则与 IME 双发）。
- IME 激活时可打印键经 `onKeyPreIme` 在输入法之前转发（见 [`输入-总览.md`](../input/输入-总览.md) §2.2）；Esc 无条件 `sendImeKey(GLFW_KEY_ESCAPE)`；`cancelImeByEsc` 只去激活。
- 输入环中 `MEOW_EV_CHAR` 与 `MEOW_EV_CHAR_MODS` 成对；翻译层按 §3 规则只消费一条。
- Tab 与 F 行由窗口级 native `key filter` 消费并自转发（`input_bridge.c`），不进入 ArkUI 的重复/缺 UP 路径（见 [`输入-总览.md`](../input/输入-总览.md) §2.1）。

## 7. 指针

- 工具/操作手册/踩坑 1–18/复现：主仓 `tools/lwjgl2/README.md`。
- 版本与支持面：[`版本支持边界.md`](../../00-current/版本支持边界.md)；状态：[`现状基线.md`](../../00-current/现状基线.md) §5 第 9、49 条。
- 共享上下文与 FML splash：[`已知限制与待解.md`](../../00-current/已知限制与待解.md) C11；[`Forge-splash-崩溃根因与共享上下文修复.md`](../../90-archive/analysis/launch/Forge-splash-崩溃根因与共享上下文修复.md)。
- 分析背景（归档，非当前事实）：[`LWJGL2-legacy适配-复盘.md`](../../90-archive/analysis/lwjgl/LWJGL2-legacy适配-复盘.md)、[`LWJGL2自编-方案.md`（归档版本）](../../90-archive/analysis/lwjgl/LWJGL2自编-方案.md)。
