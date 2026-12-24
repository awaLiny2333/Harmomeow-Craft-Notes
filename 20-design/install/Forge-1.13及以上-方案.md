# Forge 1.13 及以上（新格式安装器世代）支持机制

> 性质：**当前事实 / 机制**（Forge ≥1.13 的世代形态、安装链与启动链契约、环境与边界）。支持窗口与实机验收以 [`现状基线.md`](../../00-current/现状基线.md) §5 第 28 条、[`版本支持边界.md`](../../00-current/版本支持边界.md) 为准；未决项见 [`已知限制与待解.md`](../../00-current/已知限制与待解.md) §E/§J。
> 术语（`processor` / `outputs` 幂等 / 占位符展开 / `real-tree` / 世代 …）见 [`术语与定义.md`](../launch/术语与定义.md)。
> 相关：[`启动链-总览.md`](../launch/启动链-总览.md)（四类加载器逐世代路由）、[`安装链-总览.md`](安装链-总览.md)（四类安装链）、[`环境与载体-方案.md`](../runtime/环境与载体-方案.md)（JRE / 工具 JVM / ASM）、[`决策与不变量.md`](../launch/决策与不变量.md)、[`游戏目录兼容性-契约.md`](../storage/游戏目录兼容性-契约.md)。
> 代码路径相对 `Harmomeow-Craft-Launcher/`；真实取证档已归档，见 [`Forge-1.13及以上-调研与方案.md`](../../90-archive/analysis/launch/Forge-1.13及以上-调研与方案.md) 与 [`Forge支持-调研.md`](../../90-archive/analysis/launch/Forge支持-调研.md)。

## 0. 范围与边界

### 0.1 支持面

- **Forge 支持面 = MC 1.7–1.20.1**（政策裁决：≥1.20.2 交给 NeoForge）。
  - **应用内安装**：1.7–1.12.2 走**零 JVM** 链（legacy ≤1.8.9 解包 `install`+`versionInfo`；1.12.2 `spec:0` + 0 processor 纯复制）；**1.13–1.20.1** 走 **processor 链**（`installForgeNewVersion` + `common/data/ForgeNewInstaller.ets`）。
  - **启动侧**：1.13–1.20.1 的 Forge 实例（含外部创建）可识别并启动；1.7–1.12.2 走 LaunchWrapper + Java 8 legacy 套（见 [`启动链-总览.md`](../launch/启动链-总览.md) §2）。
- **③ 代（`ForgeBootstrap`，1.20.3+）**：**政策上范围外**，但**不是技术必然**——直启加载器主类后 ③ 代启动侧当前可用（见 §5.4 与现状基线 §5 第 28 条）；**应用内安装未适配**（③ 代另有 `hideExtract` / `serverJarPath` / `path` 带 `:shim` 等形态差异，安装链按 ①② 代建模）。
- **1.20.2–1.20.4**：**已补样**（1.20.3 / 1.20.4 真 installer 取证），**不写入支持面**；②→③ 切点 = **1.20.2 → 1.20.3**（1.20.2 主类为 `net.minecraftforge.bootstrap.BootstrapLauncher`，不在 `REAL_CLASSPATH_MAIN_CLASSES`；1.20.3+ 才是 `net.minecraftforge.bootstrap.ForgeBootstrap`）。
- **独立 OptiFine**（无 Forge / 无 LiteLoader）不在支持范围；`launchWrapperOptifineOrder` 的"丢 `optifine:launchwrapper-of`、OptiFine 置末"只在 Forge / LiteLoader 与 OptiFine 共存前提下成立（见 [`已知限制与待解.md`](../../00-current/已知限制与待解.md) §J4）。
- **安装写入边界**：只写 `versions/<id>/**` 与共享 `libraries/**`（+ assets）；不写 `launcher_profiles.json`、不留 installer / `install_profile.json`、不写我们的私有状态到游戏目录（[`游戏目录兼容性-契约.md`](../storage/游戏目录兼容性-契约.md) §2）。

### 0.2 判型：`spec` 是形态标签，"要不要 JVM"看 client processor 数

- 区分新老安装器格式的是 `install_profile.json` 的键：含 `spec` ⇒ 新形态（processor 式）；含 `install` + `versionInfo` ⇒ 真老形态（≤1.8.9，纯解包）。
- 但决定**要不要跑 JVM / 进哪条安装链**的是 **client 侧 processor 数 > 0**（`classifyForgeProfile` + `forgeClientProcessorCount`，`sides` 缺省 = 双端）：
  - `spec:0` 且 **0 processor** = **1.12.2**（`FORGE_FORM_SPEC_NO_PROCESSOR`）⇒ 零 JVM 纯复制；
  - `spec:0` / `spec:1` 且 client processor > 0（1.13.2 是 `spec:0` 但有 4–5 个 processor）⇒ processor 链；
  - 两键皆无 ⇒ `FORGE_FORM_UNSUPPORTED`，在写清单之前明确拒绝。
- **MC 版本号完全不参与判型**（`ForgeInstallProfileJson` 无 `minecraft` 约束校验）；判型与主制品形态、世代无关。

---

## 1. 四世代机制

| 世代 | MC 段 | mainClass | `-p`（module path） | `-DignoreList` / `-DmergeModules` | `arguments.jvm` | 安装 `spec` | 内嵌 `maven/` |
|---|---|---|---|---|---|---|---|
| **legacy** | ≤1.12.2 | `net.minecraft.launchwrapper.Launch` | 无 | 无 | 无（`minecraftArguments` + `--tweakClass`） | `0` + 空 processors | 有 |
| **①** | 1.13–1.16.5 | `cpw.mods.modlauncher.Launcher` | **无** | **无** | 1.13.2 完全缺失；1.16.5 仅 4 条（`-XX:+IgnoreUnrecognizedVMOptions` + `--add-exports` / `--add-opens`） | `0`（但 **processors 非空**） | **7 条（主制品必需）** |
| **②** | 1.17.1–1.20.1 | `cpw.mods.bootstraplauncher.BootstrapLauncher` | **有**（7–8 jar：bootstraplauncher + securejarhandler + asm×5 + JarJarFileSystems） | **都有** | `-DignoreList=…`、`-DmergeModules=…`、`-DlibraryDirectory=…`、`--add-modules ALL-MODULE-PATH`、4×`--add-opens`/`--add-exports`；1.20.1 另有两级 `-Dfml.*LayerLibraries` | `1`，`path: null` | 0 条（1.20.1 为 24 条） |
| **③** | ≥1.20.3（1.20.6 / 1.21.1 / 26.3 …） | `net.minecraftforge.bootstrap.ForgeBootstrap` | **无** | **无** | 极少（1.20.6/1.21.1 仅 `-Djava.net.preferIPv6Addresses=system`；26.3 另加 `-XX:+UseCompactObjectHeaders`、`-XX:StackShadowPages=32`） | `1` + `hideExtract` + `serverJarPath`，`path` 带 `:shim` | 2 条 |

- **世代切点**：`1.13`（LWJGL2→3 与安装器格式）、`1.17.1`（引入 module path）、`1.20.x` 内（module path 责任收回加载器，主类换 `ForgeBootstrap`；与 NeoForge 的 26.x 突变不同步）。
- 全部世代都是**薄 `inheritsFrom`**（`inheritsFrom = <MC 版本>`），`arguments.jvm` / `arguments.game` 由 **installer 内嵌的 `version.json`** 承载，由 `install_profile.json` 的 `"json": "/version.json"` 指明 ⇒ **启动器不自己拼 game 参数**；`-p` / `-DignoreList` / `-DmergeModules` / `-DlibraryDirectory` 也由 installer 写好，启动器只做规则过滤 + 宏展开后原样透传。
- Forge 自己的 `version.json` **不含 `natives` / `classifiers` / `extract`** ⇒ natives 完全由 vanilla 父版本承担。
- **不需要 `--installClient`、不需要 `launcher_profiles.json`**：我们走 HMCL 式自研安装，installer 只作数据容器。
- `processors` 字段名（`sides`/`jar`/`classpath`/`args`/`outputs`）与 NeoForge 逐字一致；`installertools` 版本随代漂移与我们无关（args 原样来自 profile + 占位符替换）。
- **`outputs` 在 Forge 世代普遍存在**（1.13.2 / 1.16.5 / 1.17.1 / 1.20.1 / 1.20.6 等都有）；HMCL"现代 profile 没有 outputs"只对 NeoForge 1.20.2+ 成立，不可外推到 Forge。

---

## 2. 安装侧

### 2.1 链选择与代码边界

- `VersionInstaller.installForgeVersion`：`installer.jar` 解包 → `classifyForgeProfile` → 分派：
  - `FORGE_FORM_SPEC_PROCESSORS`（1.13–1.20.1）→ **`installForgeNewVersion`** + `ForgeNewInstaller.ets`；
  - `FORGE_FORM_LEGACY`（≤1.8.9）与 `FORGE_FORM_SPEC_NO_PROCESSOR`（1.12.2）→ 零 JVM 链（见 §2.3）；
  - `FORGE_FORM_UNSUPPORTED` → 写清单前明确拒绝。
- **方案 B（代码独立）**：Forge 与 NeoForge 两条安装链**不共用实现**（`ForgeNewInstaller.ets` 不复用 `NeoForgeInstaller.ets` 的任何符号）；共享的只是**与 loader 无关的载体机理**（`VersionInstaller.runToolJvmOnce`：无窗 `:neoinstall` 进程、job 文件协议、结果文件新鲜度基线、退出码权威、软/硬超时、`16000068` 退避重试、进程探针）。理由 = **隔离风险**（NeoForge 会持续演进、可能改行为，挂一条链会把变动传染给另一侧）。逐项对应见 [`安装链-总览.md`](安装链-总览.md) §3。
- 下载源：整个安装按 **`forgeSource`**（Forge 自己的源）；vanilla 件、installer、Forge 库同一源（镜像 = 镜像优先 + 官方兜底；官方 = 仅官方）。

### 2.2 processor 链（1.13–1.20.1）关键项

- **installer jar 只当数据容器**：解包读 `install_profile.json` 与内嵌启动清单；不运行 installer 主类；复用缓存前先解一次，坏缓存即删并重下（当次自愈）。
- **processor 执行**：按 profile 顺序、只跑 client 侧、严格串行；每个 processor 起一次**无窗 `:neoinstall` 进程**（静态进程 + `STARTUP_HIDE`）；参数**原样来自 profile**（只做占位符替换）；`Main-Class` 从工具 jar 的 MANIFEST 读；`{MINECRAFT_JAR}` 用**独立 temp 副本**（工具会就地改写）；`workDir` 按"源 / 版本"隔离且 Forge ≠ NeoForge。
- **工具 JVM**：与启动 JVM **同源**（`JavaPolicy.resolveJavaRuntime` 按 MC 版本 × loader 解析 `jreId`，经 job 传给 `:neoInstallAbility`，用同一个 id 起 `startJvm`）；任何另起 JVM 必带平台伪装（[`决策与不变量.md`](../launch/决策与不变量.md) §25）。
- **产物齐备（`PATCHED` 断言）才写清单**；失败/半装只清本实例目录；共享库区不回滚（与 HMCL 同款）。
- **内嵌 `maven/**` 解包（1.13–1.16.5 必需）**：主制品 `net.minecraftforge:forge:<ver>` 与 `:universal` 的 `url` 为空（会穿透到缺省仓 404），必须取自 installer 内嵌 `maven/`（① 代恒 7 条 = 5 目录项 + 主制品 + `:universal`），靠"目标已存在即跳过"接住；**在库下载之前**完成。
- **`outputs` 幂等**：`outputs` 形态是**对象** `{输出路径: sha1}`：展开后逐项比 sha1 → **全部命中且非空 ⇒ 整条 processor 跳过**；不符 ⇒ **先删产物再抛**。判据以 sha1 为主，**仅 `.jar`** 不符时退化为「ZIP 结构可读 + 条目完整」（对齐 HMCL：processor 动态生成的 jar 在 deflate 实现不同的沙箱里 sha1 必然不符；非 `.jar` 不降级）。
- **`-DmergeModules` 按名补库**：`resolveMergeModuleEntries` 把文件名解析成同 artifact 的已声明库；**Forge 安装链不补下缺件**（只 warn；1.20.1 已验证不需要 `jna-5.10.0` 也能启动；1.17.1 真件有 `jna-platform-58.0.jar` 拼写异常）⇒ 见 [`已知限制与待解.md`](../../00-current/已知限制与待解.md) §J1。
- **`DOWNLOAD_MOJMAPS`**：② 代（1.17.1+）client 侧 processor 里有 installertools 的 `--task DOWNLOAD_MOJMAPS`；该工具硬编码 `launchermeta.mojang.com`、在工具内自建 HTTP ⇒ 镜像/源切换无效（**不可镜像**）。当前照原样当 processor 执行（用户网络可达；降级为健壮性改进，见 §J2）。
- **`PATCHED` 落共享库区且失败不回滚**（与 HMCL 同款，靠幂等续跑）。
- **工具日志落盘**：工具 stdio 归档到 `<workDir>/logs/<序号>-<label>.log`，错误消息带 `log=<路径>` + 有界摘录（`TOOL_LOG_EXCERPT_MAX=600`）；UI 现用 `.maxLines(1)` + ellipsis ⇒ 展示截断（仅展示层问题，见 §J3）。
- **installer 无强校验**：官方/镜像元数据无 installer 的 sha1（镜像端点有 hash 字段但官方只有目录名；官方源无 hash）⇒ 不做哈希校验，靠 ZIP 结构校验 + 复用期自愈（`extractArchive` 要求解出所需文件）；installer 走 `downloadFile` 以保官方兜底不丢。
- **UI 门控**：`GameVersionsView` 的 `FORGE_MIN_MC='1.7'` / `FORGE_MAX_MC='1.20.1'`；Forge ≥1.13 需 JRE 就绪前置（工具 JVM 与启动 JVM 同源）；≤1.12.2 零 JVM 分支无前置。

### 2.3 零 JVM 链（≤1.12.2）

- **legacy（≤1.8.9）**：`install` + `versionInfo`；从 installer 根内嵌 universal jar 解包到库路径 → 组装清单；不起 JVM。
- **1.12.2（`spec:0`、0 processor）**：纯复制 installer 内 `maven/…` 命中项 + 主制品到库路径 → 组装清单；不起 JVM。
- 零 JVM 面 = **1.7–1.12.2 全段**；1.13 起才真正需要工具 JVM。

### 2.4 产物形态

- 与 HMCL 双向兼容的**顶层扁平 + `patches[game, forge]`**（loader patch priority 30000）；`<id>.jar` = vanilla client jar 的复制件；loader 库落共享 `libraries/`；不留 installer / `install_profile.json`；不写 `launcher_profiles.json`；不把 forge/neoforge 模板的 `javaVersion` 写进 patch。
- 失败只清本实例；共享 `libraries/` 与下载缓存可能保留（靠幂等续跑）。

---

## 3. 启动侧

### 3.1 解析与参数能力（已具备）

| 能力 | 当前实现 |
|---|---|
| `inheritsFrom` 展开与合并（子覆盖父、基座在前） | `VersionResolver` |
| HMCL 式 `patches[]` 折叠（按 priority 升序） | `VersionResolver` |
| `arguments.jvm` / `arguments.game` 数组形态 | `MinecraftLauncher` / `VersionResolver` |
| `-p` / `--module-path` 原样透传 | 宏 `${library_directory}` / `${classpath}` / `${primary_jar}` / `${primary_jar_name}` 展开 |
| `--launchTarget` / `--fml.*` 等字面量透传 | 仅经 `ruleAllows` 过滤，无 rules 原样通过 |
| rules 过滤（os/arch/features） | `ruleAllows`：**非空 `features` 一律不命中**（本工程不声明任何 feature） |
| natives / `java.library.path` | 版本 json 参数之后统一覆盖为可写沙箱（`runDir/natives`）；native 仍按名从 el1 加载 |
| LWJGL 世代 / legacy 分流 | 轴切在 1.13（见 [`启动链-总览.md`](../launch/启动链-总览.md) §0.1） |
| 随包 ASM 覆盖（1.19.x） | `needsAsmOverride`（ModLauncher ≥10 且声明 ASM 能力 < 当前 JRE class major）；`rewriteAsmList` 同时改写 `-cp` 与 `-p`；NeoForge 刻意不替换 |

### 3.2 统一口径

- **主类一律直启 `json.mainClass`，恒不设 `-Djava.system.class.loader`**（不允许自研 system CL / 经 Java 启动器反射；见 [`决策与不变量.md`](../launch/决策与不变量.md) §0.2）。
- classpath 形态判据 = **启动形态主类**（`needsRealClasspath` + `LaunchContract.REAL_CLASSPATH_MAIN_CLASSES`）：Forge ≥1.13 / NeoForge 走 `real-tree`；launchwrapper 形态走 `ordered`；vanilla / Fabric 走 `flat`。
- `real-tree` = 按清单顺序逐条**绝对路径** + 实例 jar；**不用 `<dir>/*` 通配**（ASM 必须位于真 `<gameRoot>/libraries/org/ow2/asm/...`，见 §5.2 A）；随包 LWJGL3 jar 另从 staging 平铺目录按绝对路径补入；`org/lwjgl/*` 仍跳过（随包件替代）。
- 去重**按绝对路径**（保序），不按 artifact 名（防误合并"同包普通 jar + natives 载荷"）。
- 1.13–1.16.5 的 `-Djava.system.class.loader` 本就不设；1.17+ 直启是必需（旧 bootstrap 的 `module-info` 一个包都不导出 ⇒ 从无名模块反射会被 Java 9+ 模块系统拒）。
- **不要给 Forge 加 `-Dfml.ignoreInvalidMinecraftCertificates` / `-Dfml.ignorePatchDiscrepancies`**：当前实现不设；不是能否启动的必要条件。
- **1.19.x 的 ASM 替换**：见 [`环境与载体-方案.md`](../runtime/环境与载体-方案.md) §5。

---

## 4. 环境侧

### 4.1 JRE 供给与择一

| id | Java | 来源 | 数据令牌 |
|---|---|---|---|
| `meow_jre` | **26** | 官方 `openjdk/jdk26u` `jdk-26.0.2.1-ga`（glibc 件原地改 `.dynstr` + 自编 `libc6/libjli/libjvm`） | `26.0.2.1+1-7-r2` |
| `meow_jre_legacy` | **8** | Eclipse Adoptium Temurin `jdk8u504-b01`（data + 自编 musl `libjvm` + `libc6/libjli`） | `1.8.0_504-b01-r1` |

- 可下载 = 无（rawfile 只有这两份）；**没有 17 / 21 档**。
- `JavaPolicy.requirementFor`：Forge ≤1.12.2 → 强制 ≤8；1.13–1.16.999 → 偏好 8、上限 17（实际选 8）；1.17–1.20.4 → min 16 / prefer 17（实际落到 26）；≥1.20.5 → min 21（实际 26）。
- **Forge 1.17–1.17.1 落到 Java 26**（偏离 HMCL `MODLAUNCHER_8` 的 ≤17）：加 `max 17` 无意义（8 不满足 min 16）；将来若出问题，解法 = **补一档 JRE 17**（不是改用 8）。决策见 §5.5 与 [`已知限制与待解.md`](../../00-current/已知限制与待解.md) §C14。

### 4.2 GL 后端

| 后端 | 适用 | 备注 |
|---|---|---|
| gl4es **FPE** | legacy 1.6.x–1.12.2、1.14 及更早、1.15.x/1.16.x 的显式 GL4ES / 无桌面 GL 设备 | FPE 固定管线 |
| 系统桌面 GL（`libmeowglguard` → `libGLv4.so`，GL 4.2 core/compat） | 1.15.x/1.16.x 的 2in1/tablet 自动档（OpenGLv4 compat + `MEOW_GL_QUADS=1`；1.15 smart preflush / 1.16 none）；≥1.17（2in1/tablet） | compat 固定管线由 GL guard 的 QUADS 兼容路径兜底 |
| gl4es **core**（`MEOW_GL3`） | 1.17–26.1 无桌面 GL 的设备 | GL 3.2/3.3 core → GLES 3.2；26.2+ 不走 GL4ES |
| Vulkan（`libmeowvulkan.so` shim） | 仅 MC ≥26.2；≥26.3 自动档默认 | 26.x 才相关 |

- Forge 1.13–1.16.5 的落点：**1.13/1.14 只有 gl4es FPE 一条路**；**1.15.x/1.16.x 的 2in1/tablet 自动档走桌面 GL compat**（GL_QUADS 兼容；1.15 smart preflush / 1.16 none），无桌面 GL 设备走 gl4es FPE；**1.17–26.1 走桌面 GL core 或 gl4es core；26.2 有桌面 GL 走桌面 GL、无桌面 GL 自动 Vulkan（≥26.2 可 Vulkan；≥26.3 自动档 Vulkan）**。实际现状见 [`版本支持边界.md`](../../00-current/版本支持边界.md)、[`1.16.5-QUADS与Sodium-修复.md`](../render/gl-common/1.16.5-QUADS与Sodium-修复.md)。

### 4.3 平台限制

- 安装期必须有 JVM 宿主（processor 链），而 **phone 无独立进程 / 无窗载体** ⇒ **phone 上装不了 Forge ≥1.13**（与 NeoForge 1.20.2+ 同受限）；26.x 形态有"零 JVM"潜力（见 [`环境与载体-方案.md`](../runtime/环境与载体-方案.md) §4 与 [`已知限制与待解.md`](../../00-current/已知限制与待解.md) §E）。
- 2in1 / Tablet 的 `:neoinstall` 无窗载体可用（`STARTUP_HIDE` 仅 2in1/Tablet）。

---

## 5. 启动链定案与支持范围

### 5.1 判据收敛与真树 classpath

- **classpath 形态判据**从 loader 名收敛到 **启动形态主类**（`MinecraftLauncher.needsRealClasspath` + `LaunchContract.REAL_CLASSPATH_MAIN_CLASSES`：`cpw.mods.modlauncher.Launcher`、`cpw.mods.bootstraplauncher.BootstrapLauncher`、`net.minecraftforge.bootstrap.ForgeBootstrap`、`net.neoforged.fml.startup.Client`；另有 `loader === neoforge` 兜底）。
- **真树组装** = `assembleRealTreeClasspath`（按清单顺序逐条绝对路径 + 实例 jar + 继承式实例的基座 client jar），并在真树里对 `-DmergeModules` 点名件按名补入（已存在才补；缺件只 warn，见 §J1）。
- 平铺目录只以具名件的绝对路径参与（不再以 `<dir>/*` 通配）：随包 LWJGL3 jar、oshi 补丁件（替换而非前置）；`org/lwjgl/*` 仍跳过。
- 当前不随包 `launcher.jar` / `gson-for-launcher.jar` 桩件，二者不进任何 classpath（见 §5.4）。

### 5.2 三类形态的机制要点

**A. ① 代（1.13–1.16.5）：平铺 classpath 必然 `Missing forge!`，真树是充要修法**

- FML 的 `LibraryFinder.findLibsPath()` 取 `ClassLoader.getResource("org/objectweb/asm/Opcodes.class")` 得到 **ASM jar 的物理路径**，连续 `getParent()` ×6 当作 `libraries` 根，再拼 `net/minecraftforge/forge/<ver>/forge-<ver>-universal.jar` 只做 `Files.exists` 校验（`FMLCommonLaunchHandler.validatePaths`）。
- 平铺 staging 目录里 ASM 落在任意深度 ⇒ 上溯 6 级落到别的目录 ⇒ fatal `Missing forge!`（jar 其实在盘上）；FML 不读任何 `-D`、也不扫描 `java.class.path` 找 universal jar。⇒ **① 代不能用平铺目录承载 classpath**（换任何深度的平铺只会错成另一个值）。
- 该代 json 无 `-p`；`-XX:+IgnoreUnrecognizedVMOptions` + `--add-exports/--add-opens` 在 Java 8 上不阻塞启动（`ModLauncher` 已能正常启动）。
- 自证日志：`classpath mode=real-tree (entries=N, bytes=M)`；`classpath real-tree: asm=<path> (in-libraries=yes|no)`；`asm=(none) (in-libraries=no)`（warn 级，预兆 `Missing forge!`）。

**B. ② 代（1.17.1–1.20.1）：`-p` 由 json 提供，真树 + 直启**

- `-p`（module path）经 `${library_directory}` 宏展开为**真路径**；`-DignoreList` / `-DmergeModules` / `-DlibraryDirectory` 同由 json 自带；`BootstrapLauncher` 的 `PackageTracker` 按**包归属去重**，不产生模块化撞包。
- `-DignoreList` 依赖 `${version_name}.jar` 等于实例 jar 名（`primary_jar_name`）；类路径去重按绝对路径保序，防 `bootstraplauncher` 的 `Duplicate key`。
- 直启是必需：老 `bootstraplauncher` 的 `module-info` 不导出包，从无名模块反射会 `IllegalAccessException … does not export … to unnamed module`。

**C. ③ 代（≥1.20.3）：模块化撞包机制与当前状态**

- 冲突机制（`ForgeBootstrap.selectRuntimeModules` 把 `java.class.path` 上每条非 ModFile、非 bootLayer 的条目当模块候选，模块名取文件名；`resolveAndBind` 同时看到两个导出 `com.mojang.text2speech` 的模块 ⇒ `ResolutionException`）。
- 当前 classpath 上 `com.mojang.text2speech` 只剩真实库一个提供者（`libraries/com/mojang/text2speech/<v>/text2speech-<v>.jar`），随包 `launcher.jar` 桩件不进任何 classpath ⇒ **该撞包不再可能**。③ 代当前 `ResolutionException` 计数 = 0、可进游戏界面并干净退出（见现状基线 §5 第 28 条）。
- 已知不命中：① 代 `ModLauncher`（不做模块解析）；② 代 `BootstrapLauncher`（`PackageTracker` 去重）；NeoForge（`launcher.jar` 不进其 classpath）。
- ③ 代的 `Ignored non-exists file: …/forge-<ver>.jar` 来自 FML `validatePaths` 的正常扫描（目录只有 `-client`/`-shim`/`-universal`），非问题。
- 因此"③ 代范围外"是**政策选择**，不是技术必然；其应用内安装仍未适配（`hideExtract` / `serverJarPath` / `path` 带 `:shim`）。

### 5.3 支持范围与已验证面

- **支持面**：Forge 1.7–1.20.1（启动 + 应用内安装；≤1.12.2 零 JVM，1.13–1.20.1 processor 链）。
- **启动已验证面**（以 [`现状基线.md`](../../00-current/现状基线.md) §5 第 28 条为准）：**1.16.5**（① 代，Java 8）与 **1.20.1**（② 代，Java 26，真树形态）已进游戏；1.21.1（③ 代）可进游戏界面并干净退出（政策范围外）。**未单独验收**：1.13.2 / 1.14.x / 1.15.x（① 代中段）、1.17.1 / 1.18.2 / 1.19.x（② 代其余）、1.20.2–1.20.4（已补样，不写入支持面）。
- **边界**：1.17–1.17.1 在 Java 26 上的 `securejarhandler 0.9.54 / 1.0.8` 风险已登记（§C14）；`mergeModules` 缺点名件（§J1）；`DOWNLOAD_MOJMAPS`（§J2）；phone 侧无法装（§4.3）。

### 5.4 随包桩件与 `com.mojang.text2speech`

- 当前不随包 `launcher.jar` / `gson-for-launcher.jar`；classpath 上无我们提供的桩件（`tools/meow-launcher/` 不存在）。
- 真库才是实际提供者：ArkTS 侧库收集器（`MinecraftLauncher.collectFromJson`）**不跳过** `com.mojang.text2speech`（只跳 `org/lwjgl/*`）⇒ `text2speech-<v>.jar` 进 classpath；1.16.5 / 1.20.1 加载的是真库里的 `NarratorLinux`。
- 随包 jar 的 `Multi-Release` 不实声明已根治（打包器统一守卫，见 [`决策与不变量.md`](../launch/决策与不变量.md) §21）。

### 5.5 JRE 档位与 1.17–1.17.1 决策

- `JavaPolicy.requirementFor`：Forge 1.17–1.20.4 → `min 16 / prefer 17`；随包只有 26 与 8 ⇒ 8 被 `min 16` 挡下、**静默落到 26**；HMCL 的 `MODLAUNCHER_8`（1.16.3–1.17.1 + Forge）要求 ≤17 ⇒ 属**偏离 HMCL**。
- **决策**：**不加 `max 17` 边界**（8 太老、不满足 `min 16`）⇒ 1.17–1.17.1 继续用 26。**将来解法**：若 1.17.x Forge 在 26 上出问题，**补一档 JRE 17**（不是改用 8）。登记于 [`已知限制与待解.md`](../../00-current/已知限制与待解.md) §C14。
- 1.16.5 已以 Java 8 运行通过（① 代 + Java 8 + LWJGL3）。

---

## 6. 代码落点

- 安装：`common/data/VersionInstaller.ets`（`installForgeVersion`、`installForgeNewVersion`、`classifyForgeProfile`、`forgeClientProcessorCount`、`runToolJvmOnce`、`forgeInstallerCandidates`）；`common/data/ForgeNewInstaller.ets`（profile 类型、占位符展开、processor 计划、`outputs` 幂等与产物校验、内嵌 `maven/**` 解包）；`common/data/VersionTools.ets`、`common/state/InstallerState.ets`、`entryability/NeoInstallAbility.ets`（无窗 `:neoinstall` 载体）。
- 启动：`common/data/MinecraftLauncher.ets`（`buildLaunchArgv`、`needsRealClasspath`、`assembleRealTreeClasspath`、`needsAsmOverride`、`rewriteAsmList`、`collectFromJson`、`resolveMergeModuleEntries` 使用）；`common/constants/LaunchContract.ets`（`REAL_CLASSPATH_MAIN_CLASSES`、`FORGE_OPTIFINE_MAIN`）；`common/data/VersionResolver.ets`；`common/data/JavaPolicy.ets`；`common/data/RendererPolicy.ets`。
- 代码路径相对 `Harmomeow-Craft-Launcher/`；历史过程与取证见归档原文。

---

## 相关

- 术语：[`术语与定义.md`](../launch/术语与定义.md)
- 路由：[`启动链-总览.md`](../launch/启动链-总览.md)、[`安装链-总览.md`](安装链-总览.md)
- 环境：[`环境与载体-方案.md`](../runtime/环境与载体-方案.md)
- 定案与不变量：[`决策与不变量.md`](../launch/决策与不变量.md)
- 支持边界与已知限制：[`版本支持边界.md`](../../00-current/版本支持边界.md)、[`已知限制与待解.md`](../../00-current/已知限制与待解.md) §C14/§E/§J
- 归档取证：[`Forge-1.13及以上-调研与方案.md`](../../90-archive/analysis/launch/Forge-1.13及以上-调研与方案.md)、[`Forge支持-调研.md`](../../90-archive/analysis/launch/Forge支持-调研.md)
- 本目录索引：[`README.md`](../launch/README.md)
