# JNA native 随包（OHOS）

> 当前适配事实；历史 / 取证过程见 [archive: jna-ohos.md](../90-archive/analysis/adaptation/jna-ohos.md)。
> 状态与验收见 [`现状基线.md`](../00-current/现状基线.md) §5 第 13、30 条；已知限制见 [`已知限制与待解.md`](../00-current/已知限制与待解.md) §B8。

## 0. 一句话

**JNA 的 jar 不随包**（由游戏 libraries 提供）；我们只随包 native dispatch 库 `libjnidispatch.so`（JNA 5.15.0 源码自编，native ABI **7.0.2**，`tools/jna/`），放在 `meowlwjgls` 的 13 个组件中，使 MC 26.4 启动期的 JNA 硬加载能从 el1 成功。

## 1. 当前行为

- MC 26.4 的 `com.mojang.blaze3d.platform.NativeLibrariesBootstrap.loadLibraries()` 一开始就调 `loadJNA()` → `com.sun.jna.Native.getLastError()`；JNA jar 来自游戏 libraries（26.4 = `jna-5.19.1-mojang.jar`，期望 native ABI `7.0.4`）。
- `MinecraftLauncher.buildLaunchArgv` 设 `-Djna.boot.library.path=<选中 JRE 的 el1 libs>`（另设 `-Djna.tmpdir`）。native 在 el1 即可被 `System.load`。
- 若 el1 没有 `libjnidispatch.so`，JNA 会把自带 dispatch 库解压到 `java.io.tmpdir` / `jna.tmpdir`（`<cacheDir>/mc-run/<key>-<id>/natives/`，el2 数据区）再加载，平台对 el2 的 `dlopen` 一律拒绝 → 启动失败：
  ```
  UnsatisfiedLinkError: .../natives/jna<random>.tmp:
    Error loading shared library ...: Invalid argument
  ```
- JNA 的兼容判定 `Native.isCompatibleVersion(expected, actual)` 只比较 **major / minor**：5.19.1 期望 `7.0.4`，自编 native 报告 `7.0.2`，7.0 vs 7.0 ⇒ 通过；`Java_com_sun_jna_*` 导出面与 5.19.1 的 69 个 native 方法一一对应。
- 当前随包件已使 26.4 启动到标题界面并通过窗口 / 鼠标交互（JNA 只在启动期加载）。

## 2. 随包件与来源

| 项 | 取值 |
|---|---|
| 源码 | JNA **5.15.0**（`ref/jna`，tag `5.15.0`）+ JNA 自带 **libffi 3.4.4**（静态并入） |
| 产物 | `libs/meowlwjgls/libs/arm64-v8a/libjnidispatch.so`，**145,024 B**，sha256 `b8f4c4e8d650cb8625ebc0a0211ec5c57c80cfa8f93a761f55c6dff1be3bd854` |
| ABI / 依赖 | native ABI **7.0.2**；`DT_NEEDED` 仅 `libc.so`；69 个 `Java_com_sun_jna_*` 导出；`natives.manifest` tag `common` |
| 配方 | 主仓 `tools/jna/`：`build_jna_meow.sh`（基础脚本，参数全传）、`rebuild_for_meowcraft.sh`（本项目 wrapper，固定 5.15.0，缺 `ref/jna` 时浅 clone）、`gen_headers.py`（从 Java 源生成 JNI 常量头，不依赖 JVM）、`fficonfig.h`（aarch64-linux-ohos musl） |
| 可复现 | 两次干净重建逐字节一致（sha 恒为 `b8f4c4e8…`） |
| 分发 | 作为 generation-agnostic 组件入 `meowlwjgls`，由 HAR 静态并入 `meowjre` 与 `meowjrelegacy` 两个 HSP 的 el1；改件后重做两个 HSP + entry HAP |

- JNA jar 仍由游戏 libraries 提供；不随包、不替换。
- 许可：随包采用 JNA 的 **Apache-2.0** 分支；native 内含 libffi 3.4.4（MIT）。归属见 `Harmomeow-Craft-Launcher/THIRD-PARTY-NOTICES.md` §1、`Harmomeow-Craft-Launcher/entry/src/main/resources/rawfile/licenses/JNA-Apache-2.0.txt`、`Harmomeow-Craft-Launcher/entry/src/main/resources/rawfile/licenses/libffi-MIT.txt`。

## 3. 数据流

```
Main.main
  └─ NativeLibrariesBootstrap.loadLibraries
       └─ loadJNA()
            └─ com.sun.jna.Native.getLastError()
                 └─ Native.<clinit> → loadNativeDispatchLibrary
                      └─ jna.boot.library.path (= <HSP el1 libs>)
                           └─ System.load(<el1>/libjnidispatch.so)
```

## 4. 版本范围

- ABI 7.0.x native 覆盖 MC **1.20.5–26.4** 的 JNA 5.14.0 / 5.15.0 / 5.17.0 / 5.19.1（期望 native ABI 7.0.0 / 7.0.2 / 7.0.4）。
- JNA **4.4–5.13**（native ABI 6.x，覆盖 MC 1.16.x–1.20.2 的旧版本）会拒绝 7.0.2；这些版本的 JNA 只在可选路径出现（oshi 已由自编合成拓扑覆盖；朗读器另缺 `libflite`），不影响启动。
- 若未来 JNA 升到 7.1+（或 8.x），需重编 native；7.0.x 内的 revision 变化不需要。

## 5. 构建与验证入口

```sh
# 从 JNA 5.15.0 源码重建（自动 clone ref/jna；产物落 stuffs/research/jna/out/）
sh Harmomeow-Craft-Launcher/tools/jna/rebuild_for_meowcraft.sh
# 装入随包件并更新 natives.manifest
sh Harmomeow-Craft-Launcher/tools/lwjgl/install_natives.sh --native libjnidispatch.so=<path>
# 校验随包清单
sh Harmomeow-Craft-Launcher/tools/lwjgl/install_natives.sh --verify
```

- 换件后：`devecocli build --modules entry meowjre meowjrelegacy`，重装两个 HSP + entry HAP。
- 上机判定点：MC 26.4 启动不再出现 JNA tmp 加载失败，并继续到主菜单之后。完整验收状态见 [`现状基线.md`](../00-current/现状基线.md) §5 第 30 条。

## 6. 当前限制与残留

- **朗读器（无障碍 TTS）仍不可用**：缺 `libflite`（平台与两套 JRE 数据均无）；JNA 这一半已解决。非致命，MC 关闭朗读器后继续。见 [`已知限制与待解.md`](../00-current/已知限制与待解.md) §B8。
- 旧版 JNA（ABI 6.x）不兼容 7.0.2 native，理由与影响面见 §4。
- **oshi 的无 JNA 合成拓扑**保持有效（见 [`oshi-cpu-info.md`](oshi-cpu-info.md)），JNA 随包不改变它。

## 相关

- [`已知限制与待解.md`](../00-current/已知限制与待解.md) §B8
- 历史摘除评估 / 早期配方：[`../90-archive/analysis/supply-chain/supply-chain-retired/`](../90-archive/analysis/supply-chain/supply-chain-retired/README.md)
- 启动参数：`Harmomeow-Craft-Launcher/entry/src/main/ets/common/data/MinecraftLauncher.ets`（`-Djna.boot.library.path` / `-Djna.tmpdir`）
- 配方文档：`Harmomeow-Craft-Launcher/tools/jna/README.md`
