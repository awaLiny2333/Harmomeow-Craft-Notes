# LWJGL 世代管理（现役：现代单代 3.4.3）

> 范围：现代 LWJGL3 单代 3.4.3。随包另有 legacy LWJGL2 `liblwjgl.so`（[`LWJGL2自编-方案.md`](LWJGL2自编-方案.md)）与 SDL3 `libSDL3.so`（[`桥接-设计.md`](../render/sdl3/桥接-设计.md)），与 `liblwjgl_343{,_opengl,_stb}.so` 命名正交。
> 权威：名称/状态/验收见 [`现状基线.md`](../../00-current/现状基线.md) §1、§5 第 9 / 30 条；版本支持面见 [`版本支持边界.md`](../../00-current/版本支持边界.md)（1.6.x–26.4.x）。
> 本文只写当前机制、契约与边界；分析背景见 §7 的归档指针。

## 0. 现役事实

| 项 | 现行值 |
|---|---|
| 世代 | 仅 `3.4.3`（服务 1.13–26.x） |
| jar | `lwjgl-3.4.3.jar` 单 jar（Maven release + 净室 overlay；6185 classes，12,953,332 B；布告哈希见 [`assets-digests.txt`](../../30-supply-chain/assets-digests.txt)） |
| 世代表 | `LWJGL_GEN_TABLE` 单行（就近归并，不按版本硬失败） |
| jar 表 | `LWJGL_GEN_JARS` 单 jar；`EXPECTED_EXTRA_JARS` 白名单 |
| 令牌 | `EXTRAS_VERSION`（换 tar 内容必递增，见 §4；现役 `20261001-drop-meow-launcher`，值以 `assets-digests.txt` 为准） |
| natives | 世代号紧跟基名：`liblwjgl_343{,_opengl,_stb}.so`（同扁平目录）；`liblwjgl_343.so` 含 F2 对齐 clamp（`posix_memalign` alignment `< sizeof(void*)` 的 musl 修复）并链 libffi 3.8.3 |
| 兼容面 | overlay-3.4.3 的 **5 个 3.4.x 兼容 shim**（§3） |
| 工具 | `tools/lwjgl/`：`build_lwjgl_jar.sh` / `build_lwjgl_natives.sh` / `gen_glcap.py` / `build_libffi.sh` / `install_natives.sh` / `pack_extras.py` / `mc_lwjgl_compat_check.py` / `build_lwjgl_vma.sh` / `build_lwjgl_core_aligned_alloc_fix.sh` / `rebuild_for_meowcraft.sh` |

- `MinecraftLauncher.lwjglGeneration(jsonPath)` 解析版本 json 的 `org.lwjgl:lwjgl:<ver>`；`LWJGL_GEN_TABLE` 单行 ⇒ 所有现代版本就近归并到 3.4.3。
- `ClasspathStager` 把版本 jar 平铺到 `cacheDir/mc-cp/<key>-<id>/`，`-cp "<dir>/*"` 只吃该目录 ⇒ staging 后目录内只保留随包单份 lwjgl jar；`lwjglClasspathOk` 检出杂散 `lwjgl-<数字>*` jar。

## 1. 单代机制

### 1.1 三个天然挂点

1. **jar 选择**：`ClasspathStager` 本就按版本平铺到 `cacheDir/mc-cp/<key>-<id>/`，`-cp "<dir>/*"` 天然按版本隔离；现行该目录只有一份 `lwjgl-3.4.3.jar`。
2. **native 选择**：native 必须随包（平台对数据区文件无 fs-verity 签名 ⇒ dlopen 被拒；hvigor 只打包 `libs/<abi>/` 顶层 `.so`）。做法 = 所有世代用 `liblwjgl_<gen>{,_opengl,_stb}.so` 同处随包扁平目录，启动时经 LWJGL 官方 `bundledLibrary.nameMapper` 钩子按世代名加载。
3. **兼容面收敛**：`mc_lwjgl_compat_check.py` 对每个现代 MC 版做**成员级（含继承解析）**校验；3.4.3 相对 1.13.2–1.21.11 只缺 5 个成员（§3），补齐即等价 ⇒ 单代无需按版本选代；未来新版本也免改代码（缺什么补什么，校验器定位）。

### 1.2 改动清单

| 层 | 现行改动 |
|---|---|
| 随包 bundle（`meowcraft_extras.tar.gz`） | 单 jar `lwjgl-3.4.3.jar` + 单套 natives `liblwjgl_343{,_opengl,_stb}.so`；`pack_extras.py` 先丢弃 base tar 里所有 `lwjgl*.jar`，再放入本次 jar（防误带其它 lwjgl jar） |
| `ClasspathStager.ets` | 平铺 jars + natives；单代无需选代；`lwjglClasspathOk` 兜底检出杂散 jar |
| `MinecraftLauncher.ets` | `-Dorg.lwjgl.librarypath=<...>/natives:<el1>`（多目录）；`-Djava.library.path` 同步含前者；启动设 nameMapper + `-Dmeow.lwjgl.gen=<tag>` |
| 常量 | `LWJGL_GEN_TABLE` 单行、`LWJGL_GEN_JARS` 单 jar、`LWJGL_NAME_MAPPER`、`EXPECTED_EXTRA_JARS` 白名单 |
| GLFW overlay | 公共净室 `deltas/overlay/` + 版本相关 `deltas/overlay-3.4.3/`（`opengl/GLCapabilities.java` + `glfw/GLFW.java` + 5 个 shim） |
| GL 桥（`libmeowcraftbridge.so`） | 单份；满足 3.4.x GLFW stub 的 native 契约（IME/preedit 三方法为 Java-only 实现，桥零改动） |
| 构建工具 | `tools/lwjgl/`（参数化 `--version`/`--overlay`，产 `lwjgl-<ver>.jar`；`mc_lwjgl_compat_check.py` 做成员级兼容校验） |

### 1.3 overlay 分层

- 公共净室 overlay `deltas/overlay/`：13 个版本无关文件 —— `glfw/{CallbackBridge,Callbacks,GLFWWindowProperties,GLFWNative{Cocoa,EGL,NSGL,OSMesa,WGL,Wayland,Win32,X11}}`、`opengl/RendererInit`、`system/MeowBundledNameMapper`。
- 版本相关 `deltas/overlay-3.4.3/`：7 个文件 —— `opengl/GLCapabilities.java`、`glfw/GLFW.java`、5 个 3.4.x 兼容 shim。
- `build_lwjgl_jar.sh` 支持重复 `--overlay`（后传的覆盖先传的）；若 `deltas/overlay-<VERSION>` 存在却未传则报错（防漏传导致 jar 缺版本钉死文件）。overlay 源必须位于 `org/**` 下；合并时 overlay class 覆盖官方 class。
- `GLCapabilities` 由 `tools/lwjgl/gen_glcap.py` 从官方文件生成：注入 `RendererInit.onCreateCapabilities` / 删版本守卫 / 去短路 / `reportMissing`→false；槽位数必须与 natives 同版本（C 侧 `tlsGetFunction(index)`）。
- `GLFW.java`(3.4.3) = 公共版 + 3.4.x 独有 **IME/preedit** 三方法（MC 26.x 的 `InputConstants`/`TextInputManager` 使用）；Java-only 实现，桥零改动。
- **libffi 3.8.3**：LWJGL ≥3.4.x 链 `ffi_call_plan_*`，3.4.4 不兼容（3.8.0 起具备）；`tools/lwjgl/build_libffi.sh` 交叉编。

### 1.4 native 命名与两处锁步

- 命名 = `liblwjgl_<gen>{,_opengl,_stb}.so`（现仅 `_343`），位于 `meowlwjgls/libs/arm64-v8a/`（hvigor 只打包顶层 `.so`，故必须扁平）。
- **铺名** = `tools/lwjgl/install_natives.sh`（写 `natives.manifest`）；**查名** = overlay 净室类 `org/lwjgl/system/MeowBundledNameMapper.java`（`-Dorg.lwjgl.system.bundledLibrary.nameMapper` 与 `-Dmeow.lwjgl.gen=<tag>` 启动设置）—— 命名由这两处**锁步**决定，改一处必须同步另一处。
- 无 SONAME、`DT_NEEDED` 仅 `libc.so` ⇒ 同进程无冲突。
- **legacy LWJGL2 `liblwjgl.so` 无后缀**（`org.lwjgl.Sys.loadLibrary("lwjgl")` 只找该名，不经 mapper）；**`libSDL3.so` 亦无后缀**（`MeowBundledNameMapper` 对 SDL3 透传，tag `common`）。二者与 `liblwjgl_343{,_opengl,_stb}.so` 命名正交，同处扁平目录。
- 其它与世代无关的 native（`liblwjgl_tinyfd.so` / `liblwjgl_vma.so` / `libSDL3.so` / `libshaderc.so` / `libspirv-cross.so`）同为无世代 tag（`common`）。

### 1.5 ArkTS 消费面

- `MinecraftLauncher.lwjglGeneration(jsonPath)` 解析 `org.lwjgl:lwjgl:<ver>` 并按 `LWJGL_GEN_TABLE` 归并；`buildLaunchArgv` 设 nameMapper 属性与 `-Dmeow.lwjgl.gen`。
- `ClasspathStager` 平铺 + `lwjglClasspathOk`；常量 `LWJGL_GEN_TABLE` / `LWJGL_GEN_JARS` / `LWJGL_NAME_MAPPER` / `EXPECTED_EXTRA_JARS`；`EXTRAS_VERSION` 递增。
- `extractRawTar` 支持子目录（`type=='5'` 建目录 + 文件前 `MakeDirs`）。

## 2. 约束 / 坑

1. **natives 必须随包**：平台在安装时对每个随包 native 打 fs-verity 签名；运行时写入 el1/el2 数据区的文件无签名 ⇒ dlopen EINVAL（[`bisheng-hnp-trial.md`](../../90-archive/analysis/supply-chain/bisheng-hnp-trial.md) 实证）。native 放随包目录（`meowlwjgls/libs/arm64-v8a/`，经 meowjre 隔离空间），靠世代号紧跟基名 + nameMapper 区分。
2. **classpath 只能有一份 lwjgl jar**：`-cp "<dir>/*"` 会把目录内所有 jar 上路径；staging 后必须只留一份（`lwjglClasspathOk` 兜底）。
3. **存储**：`lwjgl-3.4.3.jar` 12,953,332 B + 3 个 native（约 1.2 MB）；压缩 tar 12,403,320 B（含 ASM 9.9.1 五件）。
4. **桥 ABI**：3.4.x stub 新增的 IME/preedit 三方法用 Java-only 实现（镜像 `glfwSetDropCallback`），`libmeowcraftbridge.so` 无需改动。
5. `libmeowcraftbridge.so` 的 `System.loadLibrary("meowcraftbridge")` 在单代下一致。

## 3. 5 个 3.4.x 兼容 shim（overlay-3.4.3）

**判据**：`tools/lwjgl/mc_lwjgl_compat_check.py` 读 MC 客户端 jar 里每一个 `org/lwjgl` 引用（解析常量池 `Methodref/Fieldref/InterfaceMethodref` → `owner.name:desc`），再在 LWJGL jar 里**沿父类/接口链**解析该成员是否被声明。3.4.3 相对 1.13.2–1.21.11 缺失类 0 个、缺失成员恰好 5 个。必须走继承链：`limit()/free()/position()` 等是继承成员，仅文件级/类级比对会误判。

| 缺失成员（3.4.x 删/改） | 使用它的 MC 版本 | 性质 |
|---|---|---|
| `glfw.GLFWImage.mallocStack(int, MemoryStack)` | 1.13.2–1.18.2 | 3.4 生成器删掉的便利静态（一行 `malloc(...)`） |
| `stb.STBIIOCallbacks.mallocStack(MemoryStack)` | 1.13.2–1.18.2 | 同上（stb_image 内存加载） |
| `stb.STBVorbisInfo.mallocStack(MemoryStack)` | 1.14.4–1.19.4 | 同上（OGG/Vorbis 音频） |
| `stb.STBImageResize.nstbir_resize_uint8(JIIIJIIII)I` | 1.13.2–1.21.11（全部现代版） | resize→**resize2** 换名；新 `nstbir_resize_uint8_linear(...)J` 形参同形 |
| `util.tinyfd.TinyFileDialogs.tinyfd_messageBox(CS,CS,CS,CS,Z)Z` | 1.16.5–1.21.11 | 3.4 把末参 `Z`→`I`、返回也从 `Z`→`I` |

- 3 个 struct 补回 `mallocStack()/callocStack()` 全族（委托现存 `malloc/calloc`，与 3.3.x 实现等价）。
- `STBImageResize` 补回 `nstbir_resize_uint8(...)I`（委托新 `..._linear(...)J`，结果 `!=0L → 1/0`；`num_channels` 1/2/3/4 映射为 resize2 的无 alpha layout）+ 公开 `stbir_resize_uint8(ByteBuffer…)Z`。
- `TinyFileDialogs` 补回 boolean 重载（CharSequence 版 + ByteBuffer 版，`aDefaultButton?1:0` 进、`!=0` 出），与 3.3.x 生成代码同语义。
- 其它 3.4.0 破坏性项（`mallocStack/callocStack` 全族、`NonnullDefault` 注解类、`MemoryUtil`→`MemoryUtilFFM`、Unsafe accessor 改包级、stb `stbir_*` 全族换名）经全量核对，MC 都不使用。
- 工具 `mc_lwjgl_compat_check.py` 在 `tools/lwjgl/`；同源辅助工具（`jar_class_dump.py` / `mc_lwjgl_ref_scan.py` / `mc_lwjgl_api_scan.py`）位于工作区 `stuffs/research/mc/tools/`。
- 方法论：改代际 / 换依赖前先做成员级全量核对 —— 比"跑一把看看"便宜，且能直接定位缺哪几个成员。

## 4. `EXTRAS_VERSION`（换 tar 内容必递增）

- tar 内容变（换 jar / native / 改名）**必须显式递增**：staging 缓存按"每版本 done 标记"判定，令牌不变会继续用旧 `cacheDir/mc-cp/<key>-<id>/` 里的旧 jar → 旧 nameMapper 找旧 so 名 → `UnsatisfiedLinkError`。
- 规范与不变量见 [`决策与不变量.md`](../launch/决策与不变量.md) §10.2；现役值与 tar 成员清单见 [`assets-digests.txt`](../../30-supply-chain/assets-digests.txt)。

## 5. 随包组成与可复现性

- `meowlwjgls/libs/arm64-v8a/` 共 **13 so**：LWJGL 现代单代 **3**（`liblwjgl_343{,_opengl,_stb}.so`）+ legacy `liblwjgl.so` + `liblwjgl_tinyfd.so` + VMA `liblwjgl_vma.so` + SDL3 `libSDL3.so` + `libshaderc.so` + `libspirv-cross.so` + gl4es `libgl4es.so` + `libopenal.so` + `libfreetype.so` + JNA `libjnidispatch.so`；`natives.manifest` **13 项**（tag 仅 `3.4.3` 与 `common`）；无 SONAME 冲突。
- 可复现性（规则见 [`可复现性标准.md`](../../50-engineering/可复现性标准.md)）：
  - `lwjgl-3.4.3.jar`：`build_lwjgl_jar.sh` 到同一 `--work` 的 2 次构建 `cmp` 一致；`pack_extras.py` 同输入同输出。
  - 3.4.3 natives：仅当绝对 `--src`/`--out` 路径相同时才逐字节可复现（native 内嵌绝对输出路径）；同路径 3 次重建 `cmp` 一致。
  - `libffi.a`：同路径 3 次重建 `cmp` 一致且与输出路径无关。
  - 详见主仓 `tools/lwjgl/README.md` §4。

## 6. 验收与边界（指针）

- 版本支持面与各版本渲染路径：[`版本支持边界.md`](../../00-current/版本支持边界.md)。
- 运行状态 / 验收记录：[`现状基线.md`](../../00-current/现状基线.md) §5 第 8、9、30 条。
- 相关边界：legacy `1.15.x/1.16.x` 的 GLv4 compat + QUADS 属渲染/GL guard 面（[`glthread-GL-guard-方案.md`](../perf/glthread-GL-guard-方案.md)）；MC 26.4 的 `lwjgl:3.4.3-mojang` 类与标准 3.4.3 逐字节相同，随包 jar/native 不换（现状基线 §5 第 30 条）；JNA native 随包与启动期加载见现状基线 §5 第 13 条。

## 7. 指针与归档背景

- 构建/配方：[`provenance-master.md`](../../30-supply-chain/provenance-master.md)；逐件清单：[`per-so-catalog.md`](../../30-supply-chain/per-so-catalog.md)；哈希：[`assets-digests.txt`](../../30-supply-chain/assets-digests.txt)。
- overlay/桥净室：[`净室桥-设计.md`](../render/glfw/净室桥-设计.md)；SDL3：[`桥接-设计.md`](../render/sdl3/桥接-设计.md)。
- 工具手册：主仓 `tools/lwjgl/README.md`。
- 分析/历史背景（归档，非当前事实）：[`LWJGL3单代收敛-决策依据.md`](../../90-archive/analysis/lwjgl/LWJGL3单代收敛-决策依据.md)、[`LWJGL3自编-阶段1历史.md`](../../90-archive/analysis/lwjgl/LWJGL3自编-阶段1历史.md)、[`LWJGL3世代管理-方案.md`（归档版本）](../../90-archive/analysis/lwjgl/LWJGL3世代管理-方案.md)。
