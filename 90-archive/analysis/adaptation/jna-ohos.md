# JNA native 随包（OHOS）

> 已归档（2026-12-24；分析/历史记录，非当前事实。当前事实见 [jna-ohos.md](../../../40-adaptation/jna-ohos.md)。）

> 机制 / 适配档。状态、验收与当前包清单见 [`../00-current/现状基线.md`](../../../00-current/现状基线.md) §5 第 13、30 条。

## 现象

MC 26.4 的启动链在 `com.mojang.blaze3d.platform.NativeLibrariesBootstrap.loadLibraries()` 一开始就调用
`loadJNA()`，后者调用 `com.sun.jna.Native.getLastError()`。JNA 的 jar 仍来自游戏的 libraries
（26.4 = `jna-5.19.1-mojang.jar`，`Version.VERSION_NATIVE = 7.0.4`）。

若随包（el1）没有 `libjnidispatch.so`，JNA 只能从 jar 里解压自带的 dispatch 库到
`java.io.tmpdir` / `jna.tmpdir`（= `<cacheDir>/mc-run/<key>-<id>/natives/`，el2 数据区），再
`System.load`。平台对 el2 的 `dlopen` 一律拒绝，启动即失败：

```
UnsatisfiedLinkError: .../natives/jna<random>.tmp:
  Error loading shared library ...: Invalid argument
```

这不是旧的「朗读器非致命」路径 —— `loadJNA()` 在 `NativeLibrariesBootstrap` 里，失败会直接终止启动。

## 根因

- `com.sun.jna.Native` 的静态初始化必须加载 native dispatch 库（`libjnidispatch.so`）。
- OHOS 只有随包只读区（el1，`bundleCodeDir`）允许 `dlopen`；`filesDir` / `cacheDir` 属 el2，禁止执行代码。
- `MinecraftLauncher.buildLaunchArgv` 早就设置了 `-Djna.boot.library.path=<选中 JRE 的 el1 libs>`，
  但此前（2026-09-09 起）`libjnidispatch.so` 已从随包件摘除，JNA 只能走 jar 解压回退 ⇒ 必然落到 el2。
- JNA 的兼容判定 `Native.isCompatibleVersion(expected, actual)` 只比较 **major / minor**，不比较 revision：
  5.19.1 期望 `7.0.4`，而 JNA 5.15.0 自编 native 报告 `7.0.2`，7.0 vs 7.0 ⇒ 通过。native 的 JNI 导出面
  （69 个 `Java_com_sun_jna_*`）与 JNA 5.19.1 的 69 个 native 方法一一对应。

## 补丁 / 分发

- 采用 **JNA 5.15.0** 源码自编的 OHOS/musl `libjnidispatch.so`（native ABI **7.0.2**，`DT_NEEDED` 仅
  `libc.so`；2026-12-15 起随包件由 `tools/jna/` 构建，sha256
  `b8f4c4e8d650cb8625ebc0a0211ec5c57c80cfa8f93a761f55c6dff1be3bd854`，145,024 B）。
- 作为 generation-agnostic 组件摆入 `libs/meowlwjgls/libs/arm64-v8a/`，由静态并入进入两个
  JRE HSP 的 el1；`libs/meowlwjgls/libs/natives.manifest` 记一条 tag `common`。
- JNA 的 **jar 不随包**：仍由游戏 libraries 提供。我们只随包 native dispatch 库。
- 2026-09-09 的「摘除 JNA」决定针对的是当时唯一消费者 oshi；oshi 的无 JNA 合成拓扑保留不变。
- **构建配方（2026-12-15 收编）**：`tools/jna/`（`build_jna_meow.sh` + `rebuild_for_meowcraft.sh`）
  固定 JNA 5.15.0 / 自带 libffi 3.4.4；JNI 常量头由 `gen_headers.py` 从 Java 源生成（不依赖 JVM），
  OHOS clang 直编；wrapper 自动 clone `ref/jna`。配方两次干净重建逐字节一致：sha256
  `b8f4c4e8d650cb8625ebc0a0211ec5c57c80cfa8f93a761f55c6dff1be3bd854`（145,024 B；69 个
  `Java_com_sun_jna_*` 导出；`DT_NEEDED` 仅 `libc.so`）。详见主仓 `tools/jna/README.md`。
- **随包件已换为配方产物**：2026-12-15 已替换 `libs/meowlwjgls/libs/arm64-v8a/libjnidispatch.so`、
  同步 `natives.manifest` 并重做两个 JRE HSP。**换装后的 26.4 已于 2026-12-15 启动到标题界面并通过窗口/鼠标交互实测**
  （本次 SDL 窗口修复验证；状态见
  [`../00-current/现状基线.md`](../../../00-current/现状基线.md) §5 第 13 条）。此前的 26.4 首次启动/进世界
  验证用的是 2026-09-09 PoC（`7f7ce2ea…`，170,264 B），现留档。
- 历史完整 PoC 配方（源码 tag、对象、当时的 SDK/工具链命令）见
  [`../90-archive/supply-chain-retired/jna-selfbuild-recipe.md`](../supply-chain/supply-chain-retired/jna-selfbuild-recipe.md)
  （归档的「摘除」结论已被 2026-12-15 的复归取代，配方本身仍适用）。

## 数据流

```
Main.main
  └─ NativeLibrariesBootstrap.loadLibraries
       └─ loadJNA()
            └─ com.sun.jna.Native.getLastError()
                 └─ Native.<clinit> → loadNativeDispatchLibrary
                      └─ jna.boot.library.path (= <HSP el1 libs>)
                           └─ System.load(<el1>/libjnidispatch.so)
```

## 版本范围

- ABI 7.0.x native 覆盖 MC 1.20.5–26.4 的 JNA 5.14.0 / 5.15.0 / 5.17.0 / 5.19.1
  （期望 native ABI 7.0.0 / 7.0.2 / 7.0.4）。
- JNA 4.4–5.13（native ABI 6.x；本仓清单覆盖到 MC 1.20.2，含 1.16.5 的 4.4、1.17.1 的 5.8、1.18.2–1.20.1 的 5.10/5.12、1.20.2 的 5.13）会拒绝 7.0.x。那些版本的 JNA 只在可选路径出现
  （oshi 已被补丁捕获；朗读器另缺 `libflite`），不影响启动。
- 若未来 JNA 升到 7.1+（或 8.x），需要重编 native；7.0.x 内的 revision 变化不需要。

## 复现与证据

- 26.4 启动期的两条原始证据（工作区根 `stuffs/test-fabric/versions/26.4/`）：
  - `stuffs/test-fabric/versions/26.4/crash-reports/crash-2026-12-10_00.46.58-client.txt`：`Loading JNA` 处 `jna*.tmp: Invalid argument`。
  - `stuffs/test-fabric/versions/26.4/crash-reports/crash-2026-12-15_19.06.09-client.txt`：JNA 已通过，下一处为 SPV 校验（见
    [`../20-design/render/shaderc-spv-full-export.md`](../../../20-design/render/shaderc/SPV全量导出-契约.md)）。
- 上机判定点：26.4 启动不再出现 JNA tmp 加载失败，并继续到主菜单之后；当前状态见现状基线 §5 第 30 条。
- 分发入口：`tools/lwjgl/install_natives.sh --native libjnidispatch.so=<path>`；校验：
  `tools/lwjgl/install_natives.sh --verify`。
- 许可证 / 归属：`Harmomeow-Craft-Launcher/THIRD-PARTY-NOTICES.md` §1、`Harmomeow-Craft-Launcher/entry/src/main/resources/rawfile/licenses/JNA-Apache-2.0.txt`
  （本项目采用 JNA 的 Apache-2.0 分支；native 另含 libffi 3.4.4，MIT，见 `libffi-MIT.txt`）。

## 相关

- [`../00-current/已知限制与待解.md`](../../../00-current/已知限制与待解.md) §B8（朗读器仍缺 `libflite`）。
- [`../90-archive/supply-chain-retired/jna-analysis.md`](../supply-chain/supply-chain-retired/jna-analysis.md)（历史摘除评估）。
- `Harmomeow-Craft-Launcher/entry/src/main/ets/common/data/MinecraftLauncher.ets`
  （`-Djna.boot.library.path` / `-Djna.tmpdir`）。
