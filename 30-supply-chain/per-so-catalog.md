# el1 逐 so 名录（per-so catalog）

> 当前随包 so 名录：**67 个** = **29** 现代 JRE（`meowjre`）+ **25** legacy JRE（`meowjrelegacy`，Java 8）+ **13** 运行时组件（`meowlwjgls`）。
> 逐件 sha256 以 [`assets-digests.txt`](assets-digests.txt) 为唯一台账；来源 / 分级 / 收编状态见 [`provenance-master.md`](provenance-master.md)；历史取证见 [archive: per-so-catalog.md](../90-archive/analysis/supply-chain/per-so-catalog.md)。
>
> 三个源目录（合计 67）：
> - **现代 JRE 29**：`Harmomeow-Craft-Launcher/libs/meowjre/libs/arm64-v8a/`
> - **legacy JRE 25**：`Harmomeow-Craft-Launcher/libs/meowjrelegacy/libs/arm64-v8a/`
> - **组件 13**：`Harmomeow-Craft-Launcher/libs/meowlwjgls/libs/arm64-v8a/`
>
> `meowlwjgls` 是 HAR：编译期把 13 个组件 native 并入 `meowjre` 与 `meowjrelegacy` 两个 HSP 的 el1（两套各一份副本）；改组件 or 同名件时两个 HSP 都要重做并同步。
> `libc++_shared.so` **不在仓库源树**，由 NDK / 构建期注入（工具链运行时组件，性质同 `libc.so`，无需自持；服务 `libopenal`、`libshaderc`、`libspirv-cross` 与自研桥）。
>
> 加载机制三合一：① JVM 自 dlopen（`OHOS_DL_DIR`）② Java `System.loadLibrary`（`java.library.path`）③ LWJGL / JNA loader（`org.lwjgl.librarypath` / `jna.boot.library.path`）。
> 复算：`sha256sum libs/{meowjre,meowjrelegacy,meowlwjgls}/libs/arm64-v8a/*.so`（三目录合计 67）。
> 自研 so（`libmeowassets` / `libmeowjrebridge` / `libmeowcraftbridge` / `libmeowglguard` / `libmeowvulkan`）为 CMake 产物，不在本名录；见 [`provenance-master.md`](provenance-master.md) §2。

## A. 现代 JRE 组（`meowjre`，29 个）

= 26 个官方 **OpenJDK 26.0.2.1（glibc）** 件原地改 `.dynstr` + 3 个自编 `libc6.so` / `libjli.so` / `libjvm.so`。自编 `libjli` / `libjvm` 源对齐官方 `openjdk/jdk26u` tag `jdk-26.0.2.1-ga`。使用者 = JVM 自己（`libjli` → `libjvm` → `java.base` 按需 dlopen）。

### A1 启动 / 常驻核心（9）

| so | 职责 | 加载时机 |
|---|---|---|
| `libjli.so` | launcher 引导库（自编；OHOS 分体 patch） | 每次（`libmeowjrebridge` 经 `JLI_Launch` 调它） |
| `libjvm.so` | HotSpot VM 本体（自编；含 `MEOW_MALLOC_SLACK` 尾部富余） | 每次 |
| `libjava.so` | java.base 核心 native | 每次 |
| `libzip.so` | zip / jar 读取 | 类加载 / 资源 |
| `libjimage.so` | jimage 模块镜像 | 模块系统 |
| `libverify.so` | 字节码校验 | 类加载 |
| `libnet.so` / `libnio.so` | 网络栈 / NIO | 联网 / IO |
| `libjsig.so` | 信号链（libjsig 前置） | 用 `-Xrs` / 信号链时 |

### A2 按特性惰性加载（13 随包）

| so | 职责 | 何时 |
|---|---|---|
| `libinstrument.so` | javaagent 支撑 | 有 `-javaagent` 时才载（默认不挂） |
| `libextnet.so` | unix domain socket 等扩展网络 | 极少 |
| `libsyslookup.so` | FFM SystemLookup 符号查询 | 极少 |
| `libjdwp.so` + `libdt_socket.so` | 调试器 | 仅调试挂 agentlib |
| `libmanagement.so` / `libmanagement_agent.so` / `libmanagement_ext.so` | JMX | 不显式开 JMX 不用 |
| `libj2gss.so` | GSS / Kerberos | 认证场景 |
| `libjaas.so` | JAAS 登录 | 极少 |
| `libprefs.so` | `java.util.prefs` | 用到才载 |
| `librmi.so` / `libsctp.so` | RMI / SCTP | 不用 |

> 未随包：`libj2pkcs11.so`、`libjawt.so`（实际 `libs/meowjre/libs/arm64-v8a/` 无此件）。

### A3 AWT / Java2D 备胎组（6 随包；原版 MC 不碰）

`libawt.so`、`libawt_headless.so`（AWT toolkit）、`libfontmanager.so`（Java2D 字体）、`libjavajpeg.so`（JPEG codec）、`libmlib_image.so`（图像加速）、`liblcms.so`（色彩管理）。只有触发 `java.awt` / `javax.imageio` 才 dlopen，vanilla 路径基本是压舱物。

> 合计：9（A1）+ 13（A2）+ 6（A3）+ 自编兼容层 **`libc6.so`**（glibc→musl shim，无版本导出）= **29**。

## A′. legacy JRE 组（`meowjrelegacy`，25 个 = Java 8）

> 服务**需要 Java 8 的实例**：Forge ≤1.12.2（LaunchWrapper，强制 Java 8 上限）；Forge 1.13–1.16.x 偏好 8（上现代 JRE 是否可行未实测）；选择逻辑见 `common/data/JavaPolicy.ets` 与 [`环境与载体-方案.md`](../20-design/runtime/环境与载体-方案.md)。
> 来源：数据件 = **Eclipse Adoptium Temurin 8**（`jdk8u504-b01`，linux/aarch64，glibc，`image_type=jdk`；官方 tar sha256 `57b7ed8a…`）；**自编 / 改造** = `libjvm.so`（musl，源码 `ref/jdk8u` / OpenJDK 8u504，HotSpot 打 OHOS 分体补丁）、`libc6.so`、`libjli.so`，另有 dynstr 改写的官方件（如 `libjava` / `libunpack`）与同哈希自编 `libfreetype.so`。数据 tar = `rawfile/meow_jre_legacy.tar.gz`（**32,333,885 B**；data token `1.8.0_504-b01-r1`）。完整配方 / digests：`Harmomeow-Craft-Launcher/tools/jre8/README.md`。

| 组 | 件 |
|---|---|
| 启动 / 常驻核心（8） | `libjli` `libjvm` `libjava` `libzip` `libverify` `libnet` `libnio` `libjsig` |
| 按特性惰性（9） | `libinstrument` `libjdwp` `libdt_socket` `libmanagement` `libj2gss` `libjaas_unix` `libsctp` `libunpack` `libsunec` |
| AWT / Java2D（6） | `libawt` `libawt_headless` `libfontmanager` `libjpeg` `libmlib_image` `liblcms` |
| 兼容层 / 其它（2） | `libc6`（glibc→musl shim）、`libfreetype`（与 `meowlwjgls` 的 `libfreetype.so` **同哈希**） |

> ⚠️ **与 `meowjre` 组的同名件**：本组与 `meowjre` 组有多个**同名但 `.dynstr` / 哈希不同**的件（Java 8 那套的对应件；两套各自在自己 HSP 里）⇒ **勿跨套混装**。组件类件（gl4es / lwjgl / openal / freetype / SDL3 等）在两个 HSP 各有一份副本，换件时两个 HSP 都要同步（`libmeowjrelegacy` 数据组里的 `libfreetype` 也须与组件同源）。

## B. 组件组（`meowlwjgls`，13 个；MC 运行时外围，Java / LWJGL 动态加载）

> 现代 LWJGL **单代 3.4.3**（服务 1.13–26.x；缺失成员由 `tools/lwjgl/deltas/overlay-3.4.3/` 的 5 个 3.4.x 兼容 shim 补齐）；另有 legacy LWJGL2 `liblwjgl.so`（1.6.x–1.12.2）与 gen-agnostic 件（`tinyfd` / `vma` / `gl4es` / `SDL3` / `shaderc` / `spirv-cross` / JNA `libjnidispatch`，manifest tag `common`）。
> 同处**扁平目录**（hvigor 只打包 `libs/<abi>/*.so` 顶层），靠**世代号紧跟基名**（现仅 `_343`，即 `liblwjgl_343{,_opengl,_stb}.so`）+ 官方 `bundledLibrary.nameMapper` 在启动期选名（命名由 `install_natives.sh` 铺名 / `MeowBundledNameMapper` 查名两处锁步，见 [`LWJGL3世代管理-方案.md`](../20-design/lwjgl/LWJGL3世代管理-方案.md) §7）。
> 目录由 `tools/lwjgl/install_natives.sh` 治理（`libs/meowlwjgls/libs/natives.manifest`：tag → 文件名 + sha256，共 13 项）；**勿手工增删 / 改名**。

| so | 身份 / 当前 sha256 | 加载者 | 作用 |
|---|---|---|---|
| `liblwjgl_343.so` | LWJGL core native @3.4.3；`e0e321b2556c29aecd33ffd5534d830feeffaf719f65805289865d738595ed17`（467,152 B；Java_ 导出 2207、T 符号 2211；链 libffi 3.8.3 + F2 `__aligned_alloc` 对齐 clamp；tag `3.4.3`） | LWJGL `System.loadLibrary`（1.13–26.x） | 内存 / loader，一切 LWJGL 地基，必载 |
| `liblwjgl_343_opengl.so` | LWJGL GL 绑定 @3.4.3；`e1f1413b8be099895b093aa5bcfe171ba96fdd9ae6d347d0a665b20d74d836ce`（Java_ 导出 2270；tag `3.4.3`） | 同上 | GL 绑定 |
| `liblwjgl_343_stb.so` | stb 图像解码 @3.4.3；`8eb4a1b8391b6bd95ba5ccf39126f091ac8de58afe0e3be259183e4bbf59343a`（Java_ 导出 224；tag `3.4.3`） | 同上 | stb 图像解码 |
| `liblwjgl.so` | legacy LWJGL2 native（自编；`be9e894be9b57d32ffd470604d689bb4b237c796750d06760f367be37a3dca62`；323,352 B；Java_ 导出 2287、T 符号 2334；JNI_VERSION=19；`DT_NEEDED` 仅 `libc.so`；tag `common`；legacy 初始客户区尺寸修复（2026-12-27）后重编，之后未重跑 3× 可复现校验；旧 `73ac4aa8…`（323,336 B）为历史） | MC 1.7–1.12 的 `org.lwjgl.*` | LWJGL2 窗口 / 输入 / 上下文；GL 取址→gl4es；服务 1.6.x–1.12.2（aarch64 只认此名，无 `64`） |
| `liblwjgl_tinyfd.so` | tinyfd（自编；`f2b126caa061b91d43ca71c1b01949b458c5d6cd7db8aec40014989398c2e95e`；gen-agnostic 无后缀，tag `common`） | LWJGL `NativeLibrariesBootstrap`（26.x eager load） | 原生文件对话框；`MeowBundledNameMapper` 原样透传 |
| `liblwjgl_vma.so` | VMA 内存分配器（自编；`479a619f99d0f74023a4361c3863976b21ca3dad4c0cac304b0b76cbe7335002`；`--release` 纯净件；`DT_NEEDED` 仅 `libc`，libc++ 静态链入；tag `common`） | `org.lwjgl.util.vma`（MC 的 Vulkan 分配） | Vulkan 显存分配（`vmaCreateAllocator` / `vmaCreateBuffer` 等）；缺件硬失败；`--diagnostic` 版不随包 |
| `libgl4es.so` | gl4es v1.1.7（自编；`46a921f50fb01078f74237c1b8c1437b0ca4b0c7bf104573ccf4af97ee0824c1`；1,291,968 B；tag `common`） | 桥 GLES 路径 / LWJGL 的 OpenGL 库（`org.lwjgl.opengl.libname`） | 桌面 GL→原生 GLES 翻译层：≤1.16 / legacy FPE + 1.17–26.1 GL3 core（`MEOW_GL3`；26.2+ 不在支持面）；当前含 24 位深度、1.16.x/Sodium 0.2.0 QUADS 静态 EBO 快路径、`GL_TEXTURE_MAX_LEVEL` / mipmap 完整性、`glGetBooleanv` 桌面能力查询、FPE `GL_RENDERER` 品牌化（`Meowcraft GL4ES using ...`；`GL_VERSION` 不变）；≥26.3 的 SDL3/renderpearl 路径不再走它 |
| `libSDL3.so` | SDL3 fork `release-3.4.22` + 自研 `ohos` 驱动（自编；`892db1b6a3272d32ea407f1e4678517a6f1555a524a971ff4624d2a39ff3be1f`；2,049,920 B；tag `common`） | `org.lwjgl.sdl`（LWJGL ≥3.4.x） | MC 26.3+ 视频 / 输入后端（含 Vulkan WSI、焦点事件、剪贴板写、打开网址、启动 / resize 共享 EGL surface 重建与失败恢复；所有 openglv4 的 GL proc 经 guard 路由，EGL 前武装校验；无逐事件输入追踪日志）；`DT_NEEDED` 含 `libnative_window` / `libc` |
| `libshaderc.so` | shaderc @`2c8cae7`（自编；`38f301ba4fe67b687542871a3371d748c6f5bc4ffe5facafccbf4258e21dd2e9`；7,816,960 B；tag `common`） | `org.lwjgl.util.shaderc.Shaderc`、`SPV` | MC 26.3+ `renderpearl` 着色器编译；26.4 起含 SPV 着色器校验（SPIRV-Tools C API 全量导出 68 个 `spv*`） |
| `libspirv-cross.so` | SPIRV-Cross @`6c09849`（自编；`93ad99077aad8fa59dfe3b253ea783b2d3484894d0bbf34b195e526d505f71d7`；tag `common`） | `org.lwjgl.util.spvc.Spvc` | MC 26.3 `renderpearl` SPIR-V 转换 |
| `libopenal.so` | OpenAL Soft 1.24.3（自编；`a404ed8690afa7872404ced0c6b83a8df605e6f402e8e223176bdd20d8866ccf`；1,201,920 B；含 OpenSL dynload 符号修复；tag `common`） | `org.lwjgl.openal` | MC 音频；默认 OHAudio 后端，OpenSL 回退；`DT_NEEDED` = `libohaudio.so` / `libhilog_ndk.z.so` / `libc++_shared.so` / `libc.so`（`libOpenSLES` 运行时加载）；见 [`ohaudio-backend.md`](../40-adaptation/ohaudio-backend.md) |
| `libfreetype.so` | FreeType 2.15.0（自编；`2bf3b634ff2caf7f43329b10327a76d090f77349d5fe29aa056373cc8c5dc4fd`；741,872 B；`DT_NEEDED` = `libz.so` / `libc.so`；tag `common`） | LWJGL freetype 绑定 | MC 字体光栅化；见 [`freetype-ohos.md`](../40-adaptation/freetype-ohos.md) |
| `libjnidispatch.so` | JNA 5.15.0 native（自编；`b8f4c4e8d650cb8625ebc0a0211ec5c57c80cfa8f93a761f55c6dff1be3bd854`；145,024 B；ABI 7.0.2；69 个 `Java_com_sun_jna_*` 导出；`DT_NEEDED` 仅 `libc.so`；tag `common`） | `com.sun.jna.Native`（JNA jar 来自游戏 libraries；`jna.boot.library.path` → 选中 JRE 的 el1） | MC 26.4 启动期 `NativeLibrariesBootstrap.loadJNA()` 的 native dispatch；JNA 5.19.1 期望 7.0.4，major/minor 7.0 兼容；见 [`jna-ohos.md`](../40-adaptation/jna-ohos.md) |

> 随包 jar（extras tar）不在本名录：`meowcraft_extras.tar.gz` 的成员（`lwjgl-3.4.3.jar` + `asm9/{asm,asm-analysis,asm-commons,asm-tree,asm-util}-9.9.1.jar`）见 [`assets-digests.txt`](assets-digests.txt) 的「meowcraft_extras jars」段与 [`provenance-master.md`](provenance-master.md) §2/§3/§4。
> 全部组件 so 的当前 sha256 与 [`assets-digests.txt`](assets-digests.txt) 一致；更换任何一件后按 `tools/lwjgl/install_natives.sh --verify` 复核，并重做两个 HSP + entry HAP。
