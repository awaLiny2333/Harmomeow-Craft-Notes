# FreeType 鸿蒙自编（libfreetype.so）

> 当前适配事实；历史 / 取证过程见 [archive: freetype-ohos.md](../90-archive/analysis/adaptation/freetype-ohos.md)。
> 相关：溯源 [`provenance-master.md`](../30-supply-chain/provenance-master.md)、逐 so [`per-so-catalog.md`](../30-supply-chain/per-so-catalog.md) §B；工具 `Harmomeow-Craft-Launcher/tools/freetype/README.md`。

## 0. 一句话

随包 `libfreetype.so` = **原版 FreeType 2.13.3 源码自编**（**无源码改动**、无本地魔改），zlib only；drop-in 替代同版本预编译件，MC 字体正常。

## 1. 当前行为与适用范围

- 版本：FreeType **2.13.3**（上游 `ref/freetype`，tag `VER-2-13-3`）。
- 数据流：MC 字体渲染 → LWJGL freetype（`org.lwjgl.util.freetype`）→ `libfreetype.so`（自编）。
- 依赖：`DT_NEEDED` = `libz.so` + `libc.so`；PNG / HarfBuzz / Brotli / Bzip2 全关。
- 验收：MC 字体正常；`FT_Library_Version` 自报 2.13.3。
- 一份 `.so` 服务全部受支持 MC 版本，无按版本分支。

## 2. 构建与验证入口

```sh
# 本项目：从 ref/freetype 拉临时 worktree(VER-2-13-3) → 构建 → 落 meowlwjgls
sh Harmomeow-Craft-Launcher/tools/freetype/rebuild_for_meowcraft.sh              # 默认 tag VER-2-13-3
sh Harmomeow-Craft-Launcher/tools/freetype/rebuild_for_meowcraft.sh VER-2-13-3   # 显式
# 通用脚本（路径全参数化）
sh Harmomeow-Craft-Launcher/tools/freetype/build_freetype_meow.sh --src <源码树> --sdk-native <SDK>/native --out <目录>
```

- 构建：OHOS clang 15 + sysroot，CMake `BUILD_SHARED_LIBS=ON`，只开 zlib（`FT_DISABLE_BZIP2/PNG/HARFBUZZ/BROTLI=ON`）；后处理 `llvm-strip --strip-unneeded` + 去 OHOS 元数据段（`.permission` / `.codesign` / `.comment`）。
- 断言：导出 `FT_*` / `FTC_*` / `TT_*` ≥ 200（当前 220；T 符号共 222，另含 `_init` / `_fini`）；构建产物落 `libs/meowlwjgls/libs/arm64-v8a/libfreetype.so`（`natives.manifest` tag `common`）。
- 当前产物：sha256 `e41fe6b927f3d6605548473a6468000855ab9ad9239ef8d6ad988a3b2e0f1167`，701,912 B（与 [`assets-digests.txt`](../30-supply-chain/assets-digests.txt) 一致）。同 tag + 同 SDK / 工具链 + 同构建路径下可复现；历史逐字节比对记录见 archive。

## 3. 分发与部署

- `libs/meowlwjgls/libs/arm64-v8a/libfreetype.so`：13 个组件之一，编译期并入 `meowjre` 与 `meowjrelegacy` 两个 HSP 的 el1。
- `libs/meowjrelegacy/libs/arm64-v8a/libfreetype.so`：legacy JRE 数据组自带件，**与组件同哈希**（同为自编 2.13.3）；换件时两处与两个 HSP 都要同步。
- 现代 JRE 的 `libfontmanager.so` 硬依赖 `libfreetype.so`（随包提供，勿改名 / 不要用别名覆盖）。
- 用户 `.minecraft` 零改动。

## 4. 升级步骤

1. `ref/freetype` 切到新 tag，用 `rebuild_for_meowcraft.sh <tag>` 重建（wrapper 默认 tag 随版本更新）。
2. 核对导出面 ≥200、`DT_NEEDED` 仅 zlib + libc；更新 `assets-digests.txt`（台账由对应维护流程更新）。
3. 重做两个 HSP + entry HAP 并装机，以 `FT_Library_Version` 自报版本与 MC 字体显示复验。

## 当前限制与残留

- 无源码补丁；如需新特性（PNG / HarfBuzz 等）须改构建开关并重验依赖与 `DT_NEEDED`。
- 不得以系统 / 其它来源同名库替换（`libfontmanager` 与其 ABI 绑定）。

## 相关

- 工具：`Harmomeow-Craft-Launcher/tools/freetype/README.md`
- 同类：[`openal-ohos.md`](openal-ohos.md)、[`ohaudio-backend.md`](ohaudio-backend.md)
