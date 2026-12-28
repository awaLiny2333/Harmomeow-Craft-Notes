# 技术资产溯源总表（Master Provenance）

> 当前资产总表：随包件与自编件的**来源 / 分级 / 收编状态 / 构建入口**（支持窗口 MC **1.6.x – 26.4.x**，含 26.4.1）。
> 逐 so 名录见 [`per-so-catalog.md`](per-so-catalog.md)；完整 SBOM / 校验和以 [`assets-digests.txt`](assets-digests.txt) 为唯一台账，本文当前哈希与其一致。
> 范围：除用户游戏目录（`stuffs/.minecraft`）外的全部随包 / 自研资产。历史分析与原表取证见 [archive: provenance-master.md](../90-archive/analysis/supply-chain/provenance-master.md)。
> **血统声明**：Pojav / Amethyst / HOML-HomoLauncher 血统已全部清除；`ref/PojavLauncher_iOS`、`ref/Amethyst-Android` 仅作工作区外部参照，不入仓库、不随包。

## 1. 分级口径

| 级 | 定义 |
|---|---|
| **完全自主（源码级）** | 源码在本仓库 / 上游源码树，且由我们的工具链**本地编译或补丁** |
| **可控·来源已核实** | 官方发布物 / 工具链件，能证明与上游一致（逐字节核对 / 官方坐标 + `.sha1`） |
| **外部历史件** | 外部预编译包转手（本机未复现），信任仅到「归因」；**当前随包件中无此类** |
| **平台依赖** | 系统能力，非应用资产 |
| **已退役** | 不再随包；git / notes 锚点可还原 |

## 2. 当前资产总览

### ① 完全自主（源码级）

| 资产 | 来源 / 构建入口 | 说明 |
|---|---|---|
| ArkTS 全量 | `entry/`、`libs/meowcraftlib/Index.ets`、`libs/meowlwjgls/Index.ets` | 入口 / 游戏窗 / 启动器 UI / 状态 / 扫描器 / 输入转发 / IME |
| `libmeowassets.so` | `entry/src/main/cpp/meowassets/{napi_init.cpp,jre_launcher.cpp}`（hvigor） | 仅 `installJre` / `extractRawTar` |
| `libmeowjrebridge.so` | `libs/meowcraftlib/src/main/cpp/meowjrebridge/meowjrebridge.cpp`（+ `meowqos.c`） | NAPI：`launchJvm`、surface、`meowSend*`、光标锁、mouse/touch/key filter、输入 tick |
| `libmeowcraftbridge.so` | `libs/meowcraftlib/src/main/cpp/meowcraftbridge/{egl_gl.c,input_bridge.c,meowcraftbridge_environ.c,meowpasteboard.c,meowqos.c,meowbt.c}` | GLFW / GL 桥本体（ring+pump / EGL / 窗口 / resize / 关窗 / grab；净室自研） |
| `libmeowglguard.so` | `libs/meowcraftlib/src/main/cpp/meowcraftbridge/meowglguard.c`（+ `meowglquads.h`） | GL guard：作 LWJGL 的 OpenGL 库，透传 `libGLv4` + 贴图上传同步 + `GL_QUADS` 兼容；见 [`glthread-GL-guard-方案.md`](../20-design/perf/glthread-GL-guard-方案.md) |
| `libmeowvulkan.so` | `libs/meowcraftlib/src/main/cpp/meowcraftbridge/meowvulkan.c` | Vulkan loader shim（MC ≥26.2 Vulkan 档）；见 [`后端-机制.md`](../20-design/render/vulkan/后端-机制.md) |
| `lwjgl-3.4.3.jar` | `tools/lwjgl/build_lwjgl_jar.sh` + `pack_extras.py` | 官方 LWJGL 8 模块（Maven，`.sha1` 校验）+ 自研净室 overlay（含 `deltas/overlay-3.4.3` 的 5 个 3.4.x 兼容 shim）→ 现代单代，服务 1.13–26.x |
| `liblwjgl_343{,_opengl,_stb}.so` | `tools/lwjgl/build_lwjgl_natives.sh` + `install_natives.sh` | `ref/lwjgl3` @3.4.3 交叉编译；core 链 libffi 3.8.3 + F2 `__aligned_alloc` 对齐 clamp；世代号紧跟基名 |
| `liblwjgl_vma.so` | `tools/lwjgl/build_lwjgl_vma.sh` | VMA 自编（release 纯净件；`--diagnostic` 不随包）；tag `common` |
| `liblwjgl.so` | `tools/lwjgl2/`（`generate_sources.sh` + `build_lwjgl2_meow.sh`） | legacy LWJGL2 native 净室重编（JNI_VERSION=19，一份服务 1.6.x–1.12.2；GL→gl4es）；当前随包件 `be9e894b…`（323,352 B；2026-12-27 初始客户区尺寸修复后重编，**未重跑 3× 可复现校验**；旧 `73ac4aa8…` 为历史） |
| `liblwjgl_tinyfd.so` | `tools/lwjgl/build_lwjgl_natives.sh` | LWJGL tinyfd（gen-agnostic，tag `common`；MC 26.x eager load） |
| `libgl4es.so` | `tools/gl4es/`（`--delta deltas/glcore`） | gl4es v1.1.7 OHOS 自编：≤1.16 / legacy FPE + 1.17–26.1 GL3 core 后端（`MEOW_GL3`；26.2+ 不在支持面）；24 位深度、QUADS 静态 EBO、`GL_TEXTURE_MAX_LEVEL` / mipmap、`glGetBooleanv` 能力查询、FPE `GL_RENDERER` 品牌化 |
| `libSDL3.so` | `tools/sdl/`（`build_sdl_meow.sh` + `patch_sdl_ohos.py`） | SDL fork `release-3.4.22` + 自研 `ohos` 视频 / 鼠标驱动 + Vulkan WSI；服务 ≥26.3 |
| `libshaderc.so` / `libspirv-cross.so` | `tools/shaderc/` | shaderc @`2c8cae7` + SPIRV-Cross @`6c09849` 等自编；`libshaderc` 导出全部 68 个 SPIRV-Tools C API `spv*`（26.4 SPV 校验） |
| `libjnidispatch.so` | `tools/jna/` | JNA 5.15.0 native（ABI 7.0.2）+ 自带 libffi 3.4.4；仅链 `libc.so`；MC 26.4 启动期加载 |
| `libffi.a` | `tools/lwjgl/build_libffi.sh` | 上游 libffi 3.8.3 OHOS 交叉编译（LWJGL ≥3.4 core 依赖） |
| `libopenal.so` | `tools/openal/`（`patch_openal_ohos.py` + `patch_openal_ohaudio.py` + `patch_openal_events_export.py`） | OpenAL Soft 1.24.3 + OHOS 移植 + 自研 OHAudio 默认后端 + `ALC_SOFT_system_events` 导出 |
| `libfreetype.so` | `tools/freetype/` | 原版 FreeType 2.15.0（无源码改动，zlib only；安全升级） |
| `oshi-overrides ×11` | `tools/oshi/`（`patch_oshi.py` / `patch_oshi_legacy.py` + `build_oshi_*` + `pack_overlay_jar.py`） | 现代 9 个 `oshi-core` + OSHI 7.7.2 FFM `oshi-common` + legacy 1.1；CPU 拓扑合成补丁 |
| `meow_jre.tar.gz`（JRE 数据） | `tools/jre26/`（`linux_slim_jre.sh` + `linux_build_zipfs_patch.sh` + `pack_jre_data.py`） | 官方 OpenJDK 26.0.2.1 数据经 jlink 瘦身（43 模块）+ `jdk.zipfs` best-effort-chmod 补丁类；确定性打包 |
| `meow_jre_legacy.tar.gz`（legacy 数据） | `tools/jre8/` | Temurin 8 数据 + 自编 `libjvm` / `libc6` / `libjli` + 随包 `libfreetype`；固定配方打包 |
| 确定性打包器 | `tools/oshi/pack_jar.py`、`tools/oshi/pack_overlay_jar.py`、`tools/lwjgl/pack_extras.py` | 固定时间戳 + 排序；jar / overlay / extras tar 共用 |
| `tools/` | `Harmomeow-Craft-Launcher/tools/` | 构建 / 打包 / 补丁脚本（各目录 README 为入口） |

### ② 可控·来源已核实（随包）

| 资产 | 来源与校验 |
|---|---|
| `asm9/{asm,asm-analysis,asm-commons,asm-tree,asm-util}-9.9.1.jar` | Maven Central 官方 5 件，逐件 `.sha1` 校验、与本地树 `cmp` 逐字节一致；原样随包于 extras tar 的 `asm9/` 子目录（启动期覆盖实例声明的旧 ASM） |
| `libc++_shared.so` | OHOS NDK 工具链件（构建期注入；装机件 == NDK 官方件） |

### ③ JRE 家族（已收编，零外部历史预编译件）

- **现代 JRE**（`meowjre` HSP，29 so）：官方 **OpenJDK 26.0.2.1（Linux/aarch64 glibc）** 26 个 lib 原地改 `.dynstr` + 自编 `libc6.so` / `libjli.so` / `libjvm.so`（源码 = 官方发布同 commit，`openjdk/jdk26u` tag `jdk-26.0.2.1-ga` @ `d55edf1cba61…`；`SOURCE_DATE_EPOCH=1784133400`）+ 官方 26.0.2.1 数据（jlink 瘦身 + `jdk.zipfs` 补丁类）。配方 `tools/jre26/`。
- **legacy JRE**（`meowjrelegacy` HSP，25 so）：**Eclipse Adoptium Temurin 8** 数据件（`jdk8u504-b01`、linux/aarch64、glibc、`image_type=jdk`，官方 tar sha256 `57b7ed8a…`；`release`：`JAVA_VERSION="1.8.0_504"`、`FULL_VERSION="1.8.0_504-b01"`、`SOURCE_REPO="https://github.com/adoptium/jdk8u.git"`）+ 自编 `libjvm.so`（musl，源码 `ref/jdk8u` / OpenJDK 8u504 + OHOS 分体补丁）、`libc6.so`、`libjli.so`，另有 dynstr 改写的官方件（如 `libjava` / `libunpack`）与同哈希自编 `libfreetype.so`。配方 `tools/jre8/`。服务 Forge ≤1.12.2（LaunchWrapper，强制 Java 8 上限）与 Forge 1.13–1.16.x（偏好 8；上现代 JRE 是否可行未实测）。
- **JRE 家族选择边界**：BiSheng（毕昇）JDK hnp 8 / 17 **不可嵌入**——其 `libjli` 无 `OHOS_DL_DIR` / `OHOS_JAVA_HOME`（整树自定位，数据目录 `.so` 会被抽走）；el1 只物化 `libs/arm64-v8a/` 顶层 `.so`，`filesDir` / `cacheDir`（el2）禁 `dlopen`，随包 native 的可执行性由安装期 fs-verity / code-sign 授予，且 `libIsolation:true` 下跨 HSP 绝对路径 dlopen 不被允许 ⇒ 只有「每 JRE 一个自足隔离 HSP（JRE so + 组件经 `meowcraftlib` HAR 静态并入）」可行。试验记录归档：[90-archive/analysis/supply-chain/bisheng-hnp-trial.md](../90-archive/analysis/supply-chain/bisheng-hnp-trial.md)。

### ④ 平台依赖（系统，非随包）

- `libGLv4` / `libEGL`（桌面 GL = Mesa Zink over Vulkan → Maleoon 916 驱动）、Mesa 25.0.1 软件栈。
- `libohaudio` / `libOpenSLES`（OpenAL 后端）、`libhilog_ndk`、`libace_napi`、`librawfile`、`libz`、`libnative_window*` 等系统 / SDK 库。
- GPU 驱动（Maleoon 916）、系统音频 HAL。

### ⑤ 已退役（不在当前清单）

- 旧原生三件套（`libpojavexec` / `libhoml_bridge` / `libdriver_helper`）、`mobileglues` / NG-GL4ES 黑盒系、`launcher.jar` / `gson-for-launcher.jar`、`patchjna_agent.jar`、`jsr305.jar` 等已不随包；留档于 git 与 [`../90-archive/analysis/supply-chain/supply-chain-retired/`](../90-archive/analysis/supply-chain/supply-chain-retired/README.md)。

## 3. 当前自编 / 魔改件的生产流程

| 产物 | 工具入口 | 关键步骤 | 输入（上游 / 来源） |
|---|---|---|---|
| `lwjgl-3.4.3.jar` | `tools/lwjgl/build_lwjgl_jar.sh` + `pack_extras.py` | 官方 8 模块下载（`.sha1`）→ 编自研净室 overlay → merge（overlay 覆盖）→ 去 META-INF/cacio → 确定性 pack → 组进 extras tar | 上游 LWJGL 3.4.3（BSD-3） |
| `liblwjgl_343{,_opengl,_stb}.so` | `tools/lwjgl/build_lwjgl_natives.sh` + `install_natives.sh`（F2 见 `build_lwjgl_core_aligned_alloc_fix.sh`） | `git archive ref/lwjgl3@3.4.3` → OHOS clang 交叉编译 core/opengl/stb（`--version-script`；core 链 libffi.a + F2 clamp）→ strip + 去元数据段 → 断言导出 / NEEDED → 命名锁步落位 | 上游 LWJGL 3.4.3；libffi 3.8.3；OHOS clang/sysroot |
| `liblwjgl_vma.so` | `tools/lwjgl/build_lwjgl_vma.sh`（默认 `--release`） | `ref/lwjgl3@3.4.3` 的 VMA 模块交叉编（libc++_static 静态链入）→ strip → 断言 → `install_natives.sh` 落位（tag `common`） | 上游 LWJGL 3.4.3 VMA；libc++_static（NDK） |
| `libffi.a` | `tools/lwjgl/build_libffi.sh` | 上游源码 → `ffi.h`（sed 占位符）+ 手写 `fficonfig.h` + 手工 TU 直编 → `llvm-ar` → 断言 11 入口 | libffi 3.8.3（MIT） |
| `libopenal.so` | `tools/openal/rebuild_for_meowcraft.sh` / `build_openal_meow.sh` | 上游源码 + OpenSL 移植 + OHAudio 后端 + 事件导出 → 交叉编 → strip → 断言导出 / `libohaudio.so` 链接 | OpenAL Soft 1.24.3（LGPL-2.0-or-later）；OHOS OHAudio C API |
| `libfreetype.so` | `tools/freetype/rebuild_for_meowcraft.sh` / `build_freetype_meow.sh` | 上游源码 → OHOS clang/CMake（zlib only）→ strip + 去 OHOS 元数据段 → 断言导出 ≥200 | FreeType 2.15.0（FTL / GPLv2） |
| `liblwjgl.so`（legacy） | `tools/lwjgl2/generate_sources.sh` + `build_lwjgl2_meow.sh` | JDK 注解处理器复刻上游 Ant `generate-all` → `javac -h` → 平台层（extgl→gl4es、EGL+OHNativeWindow、输入环、光标）OHOS clang 直编 → 断言导出 / NEEDED | LWJGL 2.9.3（`ref/lwjgl` @ `2df01dd7`，BSD-3） |
| `liblwjgl_tinyfd.so` | `tools/lwjgl/build_lwjgl_natives.sh`（gen-agnostic 段） | LWJGL `tinyfiledialogs.c` + 生成 JNI → OHOS 交叉编（无后缀，tag `common`） | LWJGL 3.4.3 内置 tinyfiledialogs（Zlib） |
| `libgl4es.so` | `tools/gl4es/rebuild_for_meowcraft.sh --delta deltas/glcore` | 上游 v1.1.7 + 自有 delta（GL3 core 后端、depth24、QUADS/EBO、MAX_LEVEL、glbool、FPE 品牌化等）→ OHOS 交叉编 → strip | ptitSeb/gl4es v1.1.7（MIT） |
| `libSDL3.so` | `tools/sdl/build_sdl_meow.sh` + `patch_sdl_ohos.py` | SDL fork `release-3.4.22` + 自研 `ohos` 视频 / 鼠标 / Vulkan WSI 驱动 → OHOS clang/CMake → 断言驱动 / 导出 | libsdl-org/SDL `release-3.4.22`（Zlib） |
| `libshaderc.so` / `libspirv-cross.so` | `tools/shaderc/build_shaderc_meow.sh` | 钉修订的 shaderc / glslang / SPIRV-Tools / SPIRV-Headers / SPIRV-Cross → OHOS clang/CMake（依赖静态并入；`-Wl,--undefined=…` 强制导出 68 个 `spv*`）→ strip | google/shaderc @`2c8cae7`、KhronosGroup/SPIRV-Cross @`6c09849`（Apache-2.0） |
| `libjnidispatch.so` | `tools/jna/build_jna_meow.sh` + `rebuild_for_meowcraft.sh` | JNA 5.15.0 + 自带 libffi 3.4.4 → OHOS clang 直编（JNI 常量头由 `gen_headers.py` 生成）→ strip → 校验 69 导出 / ABI 7.0.2 / 仅链 libc | JNA 5.15.0（Apache-2.0 分支；libffi 3.4.4 MIT） |
| `oshi-overrides ×11` | `tools/oshi/patch_oshi.py` / `patch_oshi_legacy.py` + `build_oshi{,_common,_legacy}_meow.sh` + `pack_overlay_jar.py` | 对 9 个现代 `oshi-core`、legacy 1.1 与 7.7.2 `oshi-common` 打 CPU 拓扑合成补丁 → 旧件全量 pack、7.7.2 只 overlay 改动 class → rawfile `oshi-overrides/`；运行时按 manifest 覆盖 | 上游 oshi（MIT）5.7.4 / 5.7.5 / 5.8.2 / 5.8.5 / 6.2.2 / 6.4.5 / 6.4.10 / 6.6.5 / 6.9.0 + 1.1（commit `4047d5be65`）+ 7.7.2 `oshi-common`（tag `oshi-parent-7.7.2`） |
| `asm9/*.jar` + extras tar | Maven Central 下载 + `tools/lwjgl/pack_extras.py` | 5 件 ASM 以官方 sha1 / 本地 `cmp` 校验 → 与 `lwjgl-3.4.3.jar` 一起确定性打 tar（`asm9/` 子目录） | ASM 9.9.1（BSD-3） |
| `meow_jre.tar.gz` | `tools/jre26/` | 官方 JDK26 `jlink` 裁 `lib/modules`（43 模块）+ 裁 `bin/` 到 5 件 + 编 `jdk.zipfs` 补丁类（36 个 → `home/lib/patch/jdk.zipfs/`）→ `pack_jre_data.py` 确定性打包 | OpenJDK 26.0.2.1 数据；`patches/zipfs_chmod_best_effort.py` |
| `meow_jre_legacy.tar.gz` | `tools/jre8/` | Temurin 8 数据布局整理 + 自编 `libjvm` / `libc6` / `libjli` / `libfreetype` 落位 + dynstr 改写官方件 → 固定配方打包 | Temurin 8 `jdk8u504-b01`；`ref/jdk8u`（OpenJDK 8u504） |
| ArkTS / 5 个自研 so | hvigor 内置 CMake/Ninja（无独立 tools 入口） | `entry/src/main/cpp/meowassets`、`libs/meowcraftlib/src/main/cpp/{meowjrebridge,meowcraftbridge}` 由 hvigor 构建并入 HSP；`jni.h` / `jni_md.h` 为 OpenJDK 拷贝 | 自研源码 + vendored `jni.h` |

## 4. 上游来源与许可

| 资产 | 上游 / 作者 | 许可 | 获取方式 | 我们做了什么 |
|---|---|---|---|---|
| LWJGL 8 模块 jar | LWJGL（GitHub LWJGL/lwjgl3） | BSD-3 | Maven Central `org.lwjgl:<mod>:3.4.3`（`.sha1` 校验） | 原样打底，被自研 overlay 覆盖关键类 |
| LWJGL native 源码 | 同上 | BSD-3 | `ref/lwjgl3`（tag `3.4.3`） | 交叉编译现代单代 3 so（零源码改动，仅 OHOS 编译配置）；另编 VMA |
| LWJGL2 native 源码 | LWJGL（GitHub LWJGL/lwjgl） | BSD-3 | `ref/lwjgl` @ `2df01dd7`（lwjgl2.9.3-19） | 净室重编 aarch64 `liblwjgl.so`（JNI_VERSION=19） |
| gl4es | ptitSeb/gl4es | MIT | `ref/gl4es`（v1.1.7） | OHOS 交叉编 + 自有 delta（GL3 core / depth24 / QUADS / MAX_LEVEL / glbool / 品牌化） |
| SDL3 | libsdl-org/SDL | Zlib | `ref/SDL` worktree `ref/SDL-3.4.22`（tag `release-3.4.22`） | 自研 `ohos` 视频 / 鼠标 / Vulkan WSI 驱动 + 补丁 |
| shaderc / SPIRV-Cross | google/shaderc、KhronosGroup/* | Apache-2.0 | `ref/{shaderc,glslang,SPIRV-Tools,SPIRV-Headers,spirv-cross}`（按官方 natives 钉修订） | OHOS 交叉编 + 强制导出 SPIRV-Tools C API 全量 |
| libffi | libffi 项目 | MIT | `stuffs/research/libffi/libffi-3.8.3`（release tarball） | OHOS 交叉编为 LWJGL core 静态库；3.8.3 修复覆盖 GHSA 的 aarch64 / closure / static-tramp 路径；`libffi.a` = `af2e61cf…` / 120,022 B |
| ASM（随包 9.9.1 ×5） | OW2 ASM | BSD-3-Clause | Maven Central `org.ow2.asm:{asm,asm-analysis,asm-commons,asm-tree,asm-util}:9.9.1` | 原样随包（extras tar `asm9/` 子目录）；启动期供 `needsAsmOverride` 覆盖旧 ASM |
| OpenAL Soft | kcat/openal-soft | LGPL-2.0-or-later | `ref/openal-soft`（tag `1.24.3`） | OHOS 移植 + OHAudio 后端 + 导出 `ALC_SOFT_system_events` |
| FreeType | FreeType 项目 | FTL（双许可 FTL/GPLv2） | `ref/freetype`（`VER-2-15-0`） | OHOS 交叉编（zlib only），无源码改动 |
| oshi | oshi/oshi | MIT | `ref/oshi`（现代各版本 + 7.7.2 tag）+ legacy 1.1（commit `4047d5be65`） | CPU 拓扑合成补丁 ×11 |
| OpenJDK（现代 JRE） | OpenJDK（jdk.java.net 官方件 + `openjdk/jdk26u` 源码） | GPL-2.0-only WITH Classpath-exception-2.0 | 官方 26.0.2.1 tar + 源码 `jdk-26.0.2.1-ga` | 26 lib 原地改 `.dynstr` + 自编 `libc6` / `libjli` / `libjvm` + `jdk.zipfs` 数据补丁类；`tools/jre26/` |
| Temurin 8（legacy JRE） | Eclipse Adoptium | GPLv2 + Classpath Exception | 官方 `jdk8u504-b01` linux/aarch64 tar（sha256 `57b7ed8a…`） | 数据件收编 + 自编 musl `libjvm`（`ref/jdk8u`）+ `libc6` / `libjli`；`tools/jre8/` |
| `gson` | Google gson | Apache-2.0 | 不随包（仅作 MC / Fabric / Forge 清单声明的依赖） | 无 |
| `libc++_shared.so` | LLVM libc++（OHOS NDK） | Apache-2.0 WITH LLVM-exception | OHOS NDK 工具链（构建期注入） | 无（工具链件） |
| `jni.h` / `jni_md.h` | OpenJDK | GPL+CE | 拷贝进 `meowcraftbridge/`（OHOS NDK 无 `jni.h`） | 原样 |
| 平台 GL / 系统库 | Mesa（Zink）/ OHOS SDK | — | 系统 | 无（平台依赖） |

### 4.1 JRE 精确对齐与当前 digests

自编 `libjli` / `libjvm` 的源 = 官方 OpenJDK 26.0.2.1 发布同一 commit（`release` 内嵌 `SOURCE=".:git:d55edf1cba61"`）：

- 源：`https://github.com/openjdk/jdk26u`，tag `jdk-26.0.2.1-ga` → commit `d55edf1cba61219d17565da51cd13a4d425f7c59`；`ref/jdk26u` 供容器自包含，宿主 worktree `stuffs/research/jdk26/jdk26u-src` 供 `--jdk-src` 编 `libjli`（其 `.git` 指宿主绝对路径，**不可**进容器）。
- 可复现：`SOURCE_DATE_EPOCH=1784133400` + 固定构建目录 `$HOME/meow-jvm26`；`linux_verify_jvm_repro.sh` 做 2× `cmp`（`MEOW_REPRO_N` 可调）。
- 现代 JRE 关键 digests：

| 对象 | sha256 |
|---|---|
| 官方 JDK tar | `b96b265a4a1a36c02454148891aa58ca63303cbc2d1b7979c33b4fe99e09117b` |
| 随包 `libjvm.so`（含 `MEOW_MALLOC_SLACK` 尾部富余，27,707,752 B） | `8d8a7eeef43507d6cb66b0d6c0bc748adc06b2a60f4ca750db94808be8048464` |
| 随包 `libc6.so` | `c8b06fadd6f074b8bab3069bddb537bf503ac815575b46021b6ef05121a5a723` |
| 随包 `libjli.so` | `bedc743c54d0d9acd37a5d841963b87e79659063f5d5e4222a8433cad637d089` |
| `modules.slim`（jlink 产物，43 模块，42,748,043 B） | `d7486973d16eccc577ac86a96531089184c69c6be284b5c712d30d7da1d8f0c0` |
| 随包数据 tar（`meow_jre.tar.gz`，41,233,017 B / 71 文件 = 35 基础 + 36 个 `lib/patch/jdk.zipfs/**`；令牌 `26.0.2.1+1-7-r2`） | `f17974a51a53bbdaeecdedf0230046375664137cfdb36653425864491a877fb3` |

- legacy JRE 关键 digests：

| 对象 | sha256 |
|---|---|
| 官方 Temurin 8 tar | `57b7ed8af9d48542bb49ff7894448040b17bea0a48b41677d11ecaec6129768d` |
| 随包 `libjvm.so`（自编 musl，容器编 + 魔改） | `295f7a98ae4760bd3e86efc585350698b3071a39a23622a6c4c12c820ce611dc` |
| 随包 `libc6.so`（自编兼容层） | `5d3ca113ec5455a9672f5d2ccd3e67d8ea86637762eba4006d09766a04807145` |
| 随包 `libjli.so`（自编） | `843296ad19d1aeec9b4cc834a24f981c286c1671b5e5cfb4ec6a96acbd25f3af` |
| 随包数据 tar（`meow_jre_legacy.tar.gz`，32,333,885 B；令牌 `1.8.0_504-b01-r1`） | `342a6a0a353ab66b34fee7600640d4b09e70675051539fce3af42bf2cf345215` |

- **HSP 打包会 strip native 库** ⇒ `.hsp` 内副本的尺寸 / 哈希与仓库 / 配方产物不同（预期，非篡改；实测 `libjvm.so` 27,707,752 → 22,264,392 B、符号 64681 → 0）；比对以仓库 / 配方产物为准。完整 67 个 so 与 extras 的 sha256 见 [`assets-digests.txt`](assets-digests.txt)。
- `jdk.zipfs` 数据补丁：把 `ZipFileSystem.sync()` 的 `Files.setPosixFilePermissions` 改为 best-effort（失败即忽略、jar 字节不变），经 `--patch-module jdk.zipfs=<jreHome>/lib/patch/jdk.zipfs` 投放（只覆盖 `jdk.zipfs`，不动 `lib/modules` / `jmods` / 模块哈希，不 patch `java.base`）；数据令牌随之为 `-r2`。源码点 `ref/jdk26u/src/jdk.zipfs/share/classes/jdk/nio/zipfs/ZipFileSystem.java`；补丁与构建 `tools/jre26/{patches/zipfs_chmod_best_effort.py,linux_build_zipfs_patch.sh}`。

### 4.2 当前随包件的网络来源（照 URL 可重下复核）

| 构件 | 版本 | 来源 URL | 官方 sha1 | 实测 sha256 | 大小 | 落位 | 随包? |
|---|---|---|---|---|---|---|---|
| `org.ow2.asm:asm` | 9.9.1 | `https://repo1.maven.org/maven2/org/ow2/asm/asm/9.9.1/asm-9.9.1.jar` | `2ceea6ab43bcae1979b2a6d85fc0ca429877e5ab` | `6f3828a215c920059a5efa2fb55c233d6c54ec5cadca99ce1b1bdd10077c7ddd` | 126,252 B | extras tar `asm9/asm-9.9.1.jar` | 是 |
| `org.ow2.asm:asm-analysis` | 9.9.1 | `https://repo1.maven.org/maven2/org/ow2/asm/asm-analysis/9.9.1/asm-analysis-9.9.1.jar` | `1ab8d9316ef7a67240087919a708246c37ed1660` | `6260bffc8ec008dd1b713702c7994e2c94d188a3da5bef9e87278a16df6a7522` | 35,170 B | extras tar `asm9/` | 是 |
| `org.ow2.asm:asm-commons` | 9.9.1 | `https://repo1.maven.org/maven2/org/ow2/asm/asm-commons/9.9.1/asm-commons-9.9.1.jar` | `ab35de4c537184a09339069f1a3b3aacf2289149` | `c2319e014ce7199f2b7f7d56d6bb991863168c3f4b6cd6c9f542a4937ef7ef88` | 75,010 B | extras tar `asm9/` | 是 |
| `org.ow2.asm:asm-tree` | 9.9.1 | `https://repo1.maven.org/maven2/org/ow2/asm/asm-tree/9.9.1/asm-tree-9.9.1.jar` | `b6b1b3366296163b4b1f540731aad0a2baa484d8` | `0f3555096b720b820bbacab0b515589bee0200bee099bda14c561738ae837ba1` | 51,963 B | extras tar `asm9/` | 是 |
| `org.ow2.asm:asm-util` | 9.9.1 | `https://repo1.maven.org/maven2/org/ow2/asm/asm-util/9.9.1/asm-util-9.9.1.jar` | `e51f5b0ae0b0c1960687ae970a2a3434d39d8abb` | `c5ebbbeaf68126af094b42fa4800f59bc4413abd02d95b9aefad722cd257e207` | 94,643 B | extras tar `asm9/` | 是 |
| `lwjgl-3.4.3.jar` | 3.4.3 | Maven Central `org.lwjgl:*:3.4.3`（官方 8 模块，`.sha1` 校验） | 按模块 `.sha1` | `970dbec847d2736d55a1a8a60ef8690592e0722d0da31fb5ab59845c2d7db606` | 12,953,332 B | extras tar 根 / `lwjgl-3.4.3.jar` | 是（官方模块 + 自研 overlay） |

**当前随包 extras tar**：`entry/src/main/resources/rawfile/meowcraft_extras.tar.gz` —— **6 members** / **12,403,320 B** / sha256 `7c8aa39203ed3bf2c81165a8ac6e2a76195468bcd8a11e1b1267fa9ce60dad07`；`EXTRAS_VERSION` = `20261001-drop-meow-launcher`；成员 = `lwjgl-3.4.3.jar` + `asm9/{asm,asm-analysis,asm-commons,asm-tree,asm-util}-9.9.1.jar`。组包器确定性（gzip mtime=0 / tar mtime=0 / 成员排序）。
- 校验：`tar -tzf` 计成员数 6；逐成员 `tar -xOf ./<member> | sha256sum` 与 `assets-digests.txt` 一致。
- ASM 许可：BSD-3-Clause（版权行 INRIA / France Telecom）；许可全文 `Harmomeow-Craft-Launcher/entry/src/main/resources/rawfile/licenses/ASM-BSD-3-Clause.txt`，再分发义务登记于 `Harmomeow-Craft-Launcher/THIRD-PARTY-NOTICES.md` §1。

## 5. 当前收编状态与剩余项

**收编路线**：随包件一律走「上游源码 / 官方件 → 本仓 `tools/` 配方或补丁 → 自编产物 digest 入 [`assets-digests.txt`](assets-digests.txt) → 实机回归」；不直接随包无配方的外部预编译件（新引入外部件须先补来源、校验与配方，分级登记后再随包）。

| 资产族 | 分级 | 来源 / 收编状态 |
|---|---|---|
| ArkTS + 5 个自研 so | 完全自主 | 源码在仓库；hvigor 本地构建 |
| 现代 JRE（29 so + 数据 tar） | 完全自主 / 可控 | 已收编：官方 OpenJDK 26.0.2.1 件魔改 + 自编 `libc6` / `libjli` / `libjvm` + `jdk.zipfs` 数据补丁；**零外部历史预编译件** |
| legacy JRE（25 so + 数据 tar） | 可控 + 完全自主 | 已收编：Temurin 8 官方数据件 + 自编 musl `libjvm` / `libc6` / `libjli`；配方 `tools/jre8/` |
| LWJGL 现代单代 3.4.3 / legacy 2.9.3 | 完全自主 | 已收编：官方源码 / 模块 + 自研 overlay / 补丁；单代 3.4.3（含 5 个兼容 shim） |
| gl4es / SDL3 / shaderc / spirv-cross / tinyfd / VMA | 完全自主 | 已收编：上游源码 + 自有 delta / 驱动；各版本能力见工具 README |
| OpenAL / FreeType / JNA | 完全自主 | 已收编：源码级自编（补丁 / 配方在 `tools/`） |
| oshi overrides ×11 | 完全自主 | 已收编：上游 jar + CPU 拓扑合成补丁 |
| ASM 9.9.1 ×5 | 可控·来源已核实 | 官方件原样随包（`.sha1` + `cmp`） |
| `libc++_shared.so` | 可控 / 工具链 | OHOS NDK 工具链件 |
| BiSheng hnp 8 / 17 | 不采用 | 不可嵌入（原因见 §2③）；留档 `ref/` |
| GPU 驱动 / 系统库 | 平台依赖 | 无解、也无需自持 |

**当前剩余项（backlog）**：
1. （可选）`vulkan` 模块再瘦（约 2755 类 / 6MB，仅 `GLFWVulkan` 链接，vanilla 不调）。
2. （可选）`GLCapabilities` 启动期 ~200 行 missing-function 日志收敛。
3. 可复现性边界：legacy JDK 8 是否认 `SOURCE_DATE_EPOCH` 未验（`tools/jre8/README.md` §5）；各工具 README 记录其构建 / 校验入口。
4. 每项完成标准：自编产物 digest 入 `assets-digests.txt` + 实机回归（渲染 / 输入 / IME / 关窗）。

## 6. 指针与运行布局

- 逐 so 名录：[`per-so-catalog.md`](per-so-catalog.md)；SBOM / 校验和：[`assets-digests.txt`](assets-digests.txt)（**唯一台账**）。
- 运行时资产：
  - `meowjre` HSP：`libs/meowjre/libs/arm64-v8a/` **29 so**（现代 JRE）；
  - `meowjrelegacy` HSP：`libs/meowjrelegacy/libs/arm64-v8a/` **25 so**（legacy JRE，含同名同哈希 `libfreetype.so`）；
  - 组件 13 so：`libs/meowlwjgls/libs/arm64-v8a/`（HAR；编译期并入上述两个 HSP 的 el1，两套各一份副本；`natives.manifest` 13 项，tag 仅 `3.4.3` 与 `common`）；
  - rawfile（entry）：`meow_jre.tar.gz`、`meow_jre_legacy.tar.gz`、`meowcraft_extras.tar.gz`、`oshi-overrides/`（11 jar + `manifest.txt`）。
- 现行设计 / 流程档：[`../40-adaptation/`](../40-adaptation/README.md)、[`LWJGL3世代管理-方案.md`](../20-design/lwjgl/LWJGL3世代管理-方案.md)、[`渲染链-结论.md`](../20-design/render/gl-common/渲染链-结论.md)。
- 历史归档：[`../90-archive/analysis/supply-chain/`](../90-archive/analysis/supply-chain/)、[`../90-archive/analysis/supply-chain/supply-chain-retired/`](../90-archive/analysis/supply-chain/supply-chain-retired/README.md)。
