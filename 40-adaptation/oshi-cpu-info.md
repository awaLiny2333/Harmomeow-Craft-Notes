# oshi CPU 信息鸿蒙适配（5.x–6.9.x oshi-core / 7.x FFM / legacy 1.1）

> 当前适配事实；历史 / 取证过程见 [archive: oshi-cpu-info.md](../90-archive/analysis/adaptation/oshi-cpu-info.md)。
> 相关：溯源 [`provenance-master.md`](../30-supply-chain/provenance-master.md)、[`已知限制与待解.md`](../00-current/已知限制与待解.md)（§B4）；构建/工具 `Harmomeow-Craft-Launcher/tools/oshi/README.md`。
> 状态以 [`现状基线.md`](../00-current/现状基线.md) 为准；JNA 随包见 [`jna-ohos.md`](jna-ohos.md)。

## 0. 一句话

鸿蒙沙箱禁读 `/proc/cpuinfo`、`/sys/devices/system/cpu`，导致 MC F3 的 CPU 行显示 `<unknown>`。做法：随包**自编 oshi 覆盖 jar**（上游 oshi 打 CPU 拓扑合成补丁），用 ArkTS `deviceInfo.chipType` 经 `-Dmeow.cpu.chip` 注入芯片名、用 JVM 核数合成逻辑处理器，F3 显示 `20x KirinX90`。

当前覆盖件 = **11 个 jar + `manifest.txt`**：
- 现代 9 个：`oshi-core-{5.7.4,5.7.5,5.8.2,5.8.5,6.2.2,6.4.5,6.4.10,6.6.5,6.9.0}-meow.jar`；
- OSHI 7.7.2 FFM：`oshi-common-7.7.2-meow.jar`（MC 26.4）；
- legacy：`oshi-core-1.1-meow.jar`（MC 1.15.x–1.16.x）。

## 1. 现象与根因

- **现象**：F3 屏 `CPU: <unknown>`。
- **根因链**（反汇编 MC 的 `GLX._getCpuInfo()`；26.4 的同一逻辑在 `DebugEntrySystemSpecs.getCpuInfo()`）：
  ```
  GLX._getCpuInfo() → getProcessorIdentifier()（oshi 惰性 supplier: cpuid.get()）
                        ↑ 但 AbstractCentralProcessor 构造先调 initProcessorCounts()
  ```
- `initProcessorCounts()` 在 OHOS 上读 sysfs / udev / cpuinfo 全部 `Permission denied` → 抛异常 → `LinuxCentralProcessor` 构造失败 → `_getCpuInfo()` 的 catch 保留默认 `<unknown>`；`queryProcessorId()` 从未被调用。
- 设备事实：`/proc/cpuinfo` 与 `/sys/devices/system/cpu/` 在应用沙箱不可读；ArkTS `@ohos.deviceInfo.chipType`（API 21+）给出芯片型号（本机 `KirinX90`）；C/NAPI 的 `deviceinfo.h` 无 chipType ⇒ 只在 ArkTS 侧取。

## 2. 补丁机制（`tools/oshi/patch_oshi.py`，结构感知、跨版本）

按方法名 + 花括号配对注入（不写行级 `.patch`），两处改动：

1. **`queryProcessorId()`**：在 `return new ProcessorIdentifier(cpuVendor, cpuName, ...)` 前注入：`-Dmeow.cpu.chip` 非空时用它作 `cpuName`。
2. **`initProcessorCounts()`**：整体替换为**合成拓扑**——用 `Runtime.getRuntime().availableProcessors()`（尊重 `-XX:ActiveProcessorCount`）构造 N 个 `LogicalProcessor(i,i,0)`。OHOS 沙箱里 sysfs / udev / cpuinfo 全不可读，故无条件合成；结果**不依赖 JNA / libudev 是否存在**（JNA 随包后仍用合成拓扑）。

按版本自动识别并生成对应返回类型：

| 版本段 | `initProcessorCounts` 返回类型 |
|---|---|
| 5.7.x / 5.8.x | `List<LogicalProcessor>` |
| 6.2.2 | `Pair<List<LogicalProcessor>, List<PhysicalProcessor>>` |
| 6.4.5 / 6.4.10 | `Triplet<…, List<ProcessorCache>>` |
| 6.6.5 / 6.9.0 | `Quartet<…, List<String>>` |
| 7.7.2 (FFM `oshi-common`) | `Quartet<…, @Nullable …, @Nullable …>`（类型注解归一化后识别） |

## 3. 数据流

```
ArkTS deviceInfo.chipType = "KirinX90"        [GameLauncher.readCpuChip()，:game 进程]
  → argv -Dmeow.cpu.chip=KirinX90              [MinecraftLauncher]
  → oshi 补丁读该属性                            [LinuxCentralProcessor.queryProcessorId()]
  → GLX._getCpuInfo() = "%dx %s"               [getLogicalProcessorCount() x getName()]
  → F3: 20x KirinX90
```

- 核数来自 `Runtime.availableProcessors()`（本机 20），与高级选项的 CPU 线程数同步（`-XX:ActiveProcessorCount` 影响它）。
- `-Dmeow.cpu.chip` 由 `:game` 进程的 ArkTS 侧读取（`GameAbility` 配 `"process": ":game"`）。

## 4. 分发与覆盖机制

- 覆盖件：`Harmomeow-Craft-Launcher/entry/src/main/resources/rawfile/oshi-overrides/`（11 jar + `manifest.txt`，每行 `<staged jar>=<覆盖件 jar>`）。
- `ClasspathStager.stageClasspathDir()` 平铺完成后调 `applyOshiOverrides()`：读 `manifest.txt` → `resourceManager.getRawFileContentSync()` 读覆盖件 → 覆盖 `cacheDir/mc-cp/<key>-<id>/<staged jar>`。
- **版本无关**：新增版本 = 多放一个 jar + 一行 manifest，ArkTS 代码不动。
- 覆盖写入只写 `Uint8Array` 有效区间（`buffer.slice(byteOffset, byteOffset+byteLength)`）；直接写 `.buffer` 可能写出损坏 jar。
- 26.4 的 `real-tree`（Forge / NeoForge）选件：`oshiJarBaseName` 优先识别 `oshi-common`，用 staging 的已打补丁 jar 替换；Fabric flat classpath 同样命中。
- 用户 `.minecraft` 零改动；构建脚本只**只读**用户库里的 `jna` / `slf4j` 当编译 classpath。

## 5. 版本对照（oshi ↔ MC）

来源：`tools/oshi/survey_oshi.py`（BMCLAPI 版本清单）与各版本 version json。1.17 起 33 个 release 对应 9 个 `oshi-core` 版本；26.4 改为 `oshi-common` + `oshi-core-ffm` 7.7.2；1.15.x / 1.16.x 用 oshi 1.1。

| oshi | MC release |
|---|---|
| **7.7.2（FFM：`oshi-common` + `oshi-core-ffm`）** | 26.4 |
| **6.9.0** | 26.3, 26.2, 26.1.2, 26.1.1, 26.1, 1.21.11 |
| **6.6.5** | 1.21.10, 1.21.9, 1.21.8, 1.21.7, 1.21.6, 1.21.5, 1.21.4 |
| **6.4.10** | 1.21.3, 1.21.2, 1.21.1, 1.21, 1.20.6, 1.20.5 |
| **6.4.5** | 1.20.4, 1.20.3, 1.20.2 |
| **6.2.2** | 1.20.1, 1.20, 1.19.4, 1.19.3 |
| **5.8.5** | 1.19.2, 1.19.1, 1.19, 1.18.2 |
| **5.8.2** | 1.18.1, 1.18 |
| **5.7.5** | 1.17.1 |
| **5.7.4** | 1.17 |
| **1.1（legacy）** | 1.15.x、1.16.x |

- 覆盖件按 staged jar 文件名命中；未覆盖 / 未声明的版本**优雅降级**为 `<unknown>`（回到上游行为，不崩）。
- `ref/oshi` 是完整 git 仓库（含所需 tags；7.7.2 源码已 fetch）。
- 当前实证：MC 1.21.10（oshi 6.6.5）、26.4 Fabric（OSHI 7.7.2 FFM）、1.16.5（legacy 1.1）F3 均显示 `20x KirinX90`；26.4 NeoForge 的 `real-tree` classpath 首项为 staging 的 `oshi-common-7.7.2.jar`，实机未见异常。

## 6. GPU（崩溃报告）：当前不做

| 位置 | 来源 | OHOS 现状 |
|---|---|---|
| F3 `GPU:` 行 | **OpenGL 字符串**（`GlStateManager._getString`，非 oshi） | 正确（Mesa Zink → Vulkan → Maleoon 916） |
| 崩溃报告 `Graphics Card #N` | oshi `getGraphicsCards()` → `lspci -vnnm` / `lshw` | 空（OHOS 无 lspci / lshw） |

- MC 的 `SystemReport`（`ae.class`）用 `oshi.hardware.GraphicsCard`；oshi Linux 实现跑 `lspci`，空则 `lshw`。
- 修法同 CPU 套路（`-Dmeow.gpu.*` + patch `LinuxGraphicsCard.getGraphicsCards()`），**优先级低于 CPU，当前不做**；仅崩溃报告可见。见 [`已知限制与待解.md`](../00-current/已知限制与待解.md) §B4。

## 7. 构建环境约束

- **本机 agent shell 跑不了 JVM**（`Failed to mark memory page as executable`）→ `javac` 由拥有者在可跑 JVM 的 shell 执行（用户 shell 可用 BiSheng JDK 17.0.13）。
- **C/C++ 可自编**：`clang` 15.0.4（target aarch64-unknown-linux-ohos）+ `cmake` + `ninja` + OHOS SDK sysroot。
- 本地无 `mvn` / `gradle` / `ant`；有 `python3` / `unzip` / `zip` / `curl`。app 自带 JRE 无 `bin/javac`，但 `lib/modules` 含 `jdk.compiler`。

## 8. 构建与复现入口

```sh
# 1a) 现代 ≤6.x 的 9 个 oshi-core（worktree + patch + javac + pack；javac 由人跑）
sh Harmomeow-Craft-Launcher/tools/oshi/rebuild_for_meowcraft.sh 5.7.4 5.7.5 5.8.2 5.8.5 6.2.2 6.4.5 6.4.10 6.6.5 6.9.0
# 1b) OSHI 7.7.2 FFM common 覆盖件（只编一个 class 并 overlay 到上游 jar；javac 由人跑）
sh Harmomeow-Craft-Launcher/tools/oshi/rebuild_common_for_meowcraft.sh 7.7.2
# 1c) legacy oshi 1.1（MC 1.15.x–1.16.x；javac 由人跑）
sh Harmomeow-Craft-Launcher/tools/oshi/rebuild_legacy_for_meowcraft.sh
# → entry/src/main/resources/rawfile/oshi-overrides/*.jar + manifest.txt

# 2) 部署：重做 HSP + HAP 并安装
devecocli build --modules entry meowjre meowjrelegacy
```

- 通用脚本（路径全参数化）：`build_oshi_meow.sh`、`build_oshi_common_meow.sh`、`build_oshi_legacy_meow.sh`、`patch_oshi.py`、`patch_oshi_legacy.py`、`pack_overlay_jar.py`、`survey_oshi.py`；说明见 `tools/oshi/README.md`。
- manifest 由现代脚本合并写入（legacy 脚本就地追加，不清空其它条目）。

## 9. OSHI 7.7.2 FFM / MC 26.4

MC 26.4 的 version json 改用 OSHI 7.7.2 拆分件：
- `oshi-common-7.7.2.jar`：共享 API / 抽象类 / 工具，目标 Java 8；Linux CPU 的 `LinuxCentralProcessor` 在这里（`oshi/hardware/common/platform/linux/`）；
- `oshi-core-ffm-7.7.2.jar`：Java 25 FFM provider（`oshi.ffm.SystemInfo`，priority 20）；`LinuxCentralProcessorFFM` 继承 common 的 `LinuxCentralProcessor`；common 另有 nativefree provider（priority 0）。

修法与当前产物：
- `patch_oshi.py` 兼容 7.x 的 `@Nullable` 类型注解（只归一化 fallback 判定用的返回类型串，方法签名不改）。
- 新增 `build_oshi_common_meow.sh` / `rebuild_common_for_meowcraft.sh` / `pack_overlay_jar.py`：从 tag `oshi-parent-7.7.2` 只编 `LinuxCentralProcessor.java`（`--release 8`，仅需 oshi-common 上游 jar + slf4j + jspecify），把编译出的 2 个 class overlay 到上游 `oshi-common-7.7.2.jar`；上游 manifest、`module-info.class`、`META-INF/services` 与全部未改 class 原样保留。
- 产物 `oshi-common-7.7.2-meow.jar`：**1,086,158 B**，sha256 `902abbf163b763c25828c4af4cec394cfa603d3ec8fd5c8e631f2b8b63ace342`；manifest 行 `oshi-common-7.7.2.jar=oshi-common-7.7.2-meow.jar`。
- 覆盖范围：26.4 Fabric 的 flat staging 与 Forge / NeoForge 的 `real-tree`（`oshiJarBaseName` 优先 `oshi-common`）。
- `javac` 仍需拥有者执行；命令见 §8 与 `tools/oshi/README.md` §2.7。

## 10. legacy oshi 1.1（MC 1.15.x–1.16.x）

- MC **1.15.x / 1.16.x** 声明 `oshi-project:oshi-core:1.1`（老 API：`HardwareAbstractionLayer.getProcessors()`（复数）→ `Processor.getName()`），与现代 oshi（5.7.4–6.9.0 的 `getProcessor()` 单数 + `oshi/hardware/platform/linux/LinuxCentralProcessor`）不兼容；直接替换会 `NoSuchMethodError`。
- aarch64 的 `/proc/cpuinfo` 无 `model name` 行 → 老 oshi 的 `getName()` 恒为 `null`（F3 显示 `<n>x null`）。
- 修法（`tools/oshi/patch_oshi_legacy.py`）：`CentralProcessor.getName()` 返回 `-Dmeow.cpu.chip`；`LinuxHardwareAbstractionLayer.getProcessors()` 核数回落 `Runtime.availableProcessors()`（修掉 `<n>x`）。
- 1.1 无 tag / Maven Central 无该版 → 源码用 git commit `4047d5be65`（1.1 版 jar 构建日前最近提交）；依赖 JNA **3.4.0**。
- 构建：`sh tools/oshi/rebuild_legacy_for_meowcraft.sh`（`javac` 由人跑）；manifest 就地追加 `oshi-core-1.1.jar=oshi-core-1.1-meow.jar`。
- 结果：1.16.5 F3 = `20x KirinX90`；1.15.x 声明同一 `oshi-core-1.1`，按文件名命中同一覆盖件（F3 名称单独验收以 1.16.5 为准）。工具说明见 `tools/oshi/README.md` §2.6。

## 相关

- 溯源：[`provenance-master.md`](../30-supply-chain/provenance-master.md)、历史评估 [`../90-archive/analysis/supply-chain/supply-chain-retired/`](../90-archive/analysis/supply-chain/supply-chain-retired/README.md)
- 待解：[`已知限制与待解.md`](../00-current/已知限制与待解.md)（§B4）
- 脚本/补丁：主仓 `Harmomeow-Craft-Launcher/tools/oshi/README.md`、`tools/oshi/patch_oshi.py`、`patch_oshi_legacy.py`、`build_oshi_meow.sh`、`build_oshi_common_meow.sh`、`build_oshi_legacy_meow.sh`、`pack_overlay_jar.py`
