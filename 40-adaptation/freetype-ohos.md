# FreeType 鸿蒙自编（libfreetype.so）

> 当前适配事实；历史 / 取证过程见 [archive: freetype-ohos.md](../90-archive/analysis/adaptation/freetype-ohos.md)。
> 相关：溯源 [`provenance-master.md`](../30-supply-chain/provenance-master.md)、逐 so [`per-so-catalog.md`](../30-supply-chain/per-so-catalog.md) §B；工具 `Harmomeow-Craft-Launcher/tools/freetype/README.md`。

## 0. 一句话

随包 `libfreetype.so` = **原版 FreeType 2.15.0 源码自编**（**无源码改动**、无本地魔改），zlib only；与 MC 26.x 官方使用的 `lwjgl-freetype:3.4.3-mojang-2.15.0` 对齐，并修复 1.20.5+ 的 TTF 资源包安全攻击面。

## 1. 当前行为与适用范围

- 版本：FreeType **2.15.0**（上游 `ref/freetype`，tag `VER-2-15-0`，commit `37515cf5…`）。
- 数据流：MC 字体渲染 → LWJGL freetype（`org.lwjgl.util.freetype`）→ `libfreetype.so`（自编）。
- 依赖：`DT_NEEDED` = `libz.so` + `libc.so`；PNG / HarfBuzz / Brotli / Bzip2 全关。
- MC 1.20.5+ 使用 FreeType；1.13.2–1.19.4 使用 STB TrueType，不经过本库。26.2+ 启动期 eager load `freetype`。
- 26.4 原版默认字体为 bitmap + unifont；TTF 路径主要由资源包/模组的 `ttf` provider 使用（安全验收需带 TTF 的资源包）。
- 一份 `.so` 服务全部受支持 MC 版本，无按版本分支。

## 2. 为什么升级（安全）

- 2.13.3 的 `Ins_SHZ` 字节码路径存在越界写攻击面；修复（`1803559c` / `7d600a02` / `6d0ae3ae`，2026-04）只在 **2.15.0**，2.14.2/2.14.3 不含。MC 1.20.5–26.4 的自编件均使用 2.13.3，因而都落在该攻击面内；26.4 官方包已是 2.15.0，但随包 el1 自编件会覆盖它。
- `CVE-2026-95512` 是 CID loader 的资源耗尽 DoS（CWE-400），**不是**上述 TTF RCE；`CVE-2026-27171` 是 gzip 安全修复。两者也都在 2.15.0 中。
- 2.14.2 的 LCD filtering 变化对本构建无影响（subpixel 关闭、MC 不调用 LCD/Face_Properties）。

## 3. 构建与验证入口

```sh
# 本项目：从 ref/freetype 拉临时 worktree(VER-2-15-0) → 构建 → 落 meowlwjgls
sh Harmomeow-Craft-Launcher/tools/freetype/rebuild_for_meowcraft.sh              # 默认 tag VER-2-15-0
sh Harmomeow-Craft-Launcher/tools/freetype/rebuild_for_meowcraft.sh VER-2-15-0   # 显式
# 通用脚本（路径全参数化）
sh Harmomeow-Craft-Launcher/tools/freetype/build_freetype_meow.sh --src <源码树> --sdk-native <SDK>/native --out <目录>
```

- 构建：OHOS clang 15 + sysroot，CMake `BUILD_SHARED_LIBS=ON`，只开 zlib（`FT_DISABLE_BZIP2/PNG/HARFBUZZ/BROTLI=ON`）；后处理 `llvm-strip --strip-unneeded` + 去 OHOS 元数据段（`.permission` / `.codesign` / `.comment`）。
- 断言：导出 `FT_*` / `FTC_*` / `TT_*` ≥ 200（当前 220；T 符号共 222，另含 `_init` / `_fini`）；构建产物落 `libs/meowlwjgls/libs/arm64-v8a/libfreetype.so`（`natives.manifest` tag `common`）。
- 当前产物：sha256 `2bf3b634ff2caf7f43329b10327a76d090f77349d5fe29aa056373cc8c5dc4fd`，741,872 B（与 [`assets-digests.txt`](../30-supply-chain/assets-digests.txt) 一致）。**2× 同路径 clean rebuild + `cmp` 一致**；2.15.0 无外部 OHOS 参照件，不再做 `.text/.rodata` 逐字节对比。

## 4. 分发与部署

- `libs/meowlwjgls/libs/arm64-v8a/libfreetype.so`：13 个组件之一，编译期并入 `meowjre` 与 `meowjrelegacy` 两个 HSP 的 el1。
- `libs/meowjrelegacy/libs/arm64-v8a/libfreetype.so`：legacy JRE 数据组自带件，**与组件同哈希**；换件时两处与两个 HSP 都要同步。
- 现代 JRE 的 `libfontmanager.so` 硬依赖 `libfreetype.so`（随包提供，勿改名 / 不要用别名覆盖）。
- 用户 `.minecraft` 零改动。

## 5. 升级步骤

1. `git -C ref/freetype fetch origin tag VER-2-15-0`；用 `rebuild_for_meowcraft.sh` 重建（wrapper 默认 tag 已为 `VER-2-15-0`）。
2. 核对导出面、`DT_NEEDED`、SONAME；按需更新 `assets-digests.txt` 等台账。
3. 重做两个 HSP + entry HAP 并装机，以正常/含 hinting 的 TTF 资源包复验字体（含中文/聊天/F3）；**当前件随两个 HSP 装入；26.4/26.3 常规启动已由 `现状基线` §5 第 41 条确认；含 TTF 资源包的字体路径未专项验收**。

## 当前限制与残留

- 无源码补丁；如需新特性（PNG / HarfBuzz 等）须改构建开关并重验依赖与 `DT_NEEDED`。
- 不得以系统 / 其它来源同名库替换（`libfontmanager` 与其 ABI 绑定）。
- 2.15.0 的 `TT_CONFIG_OPTION_VARC` / cmap format 15 默认开启，属于新增解析面，上游同版本已带安全修复；需正常 TTF 回归。
- lwjgl-stb 3.4.3 的 STB image 解码风险不在本次范围，另案评估。

## 相关

- 工具：`Harmomeow-Craft-Launcher/tools/freetype/README.md`
- 同类：[`openal-ohos.md`](openal-ohos.md)、[`ohaudio-backend.md`](ohaudio-backend.md)
