# libshaderc：导出 SPIRV-Tools C API 全量符号（MC 26.4 的 SPV 校验）

> 机制 / 构建契约档。当前状态与验收见 [`现状基线.md`](../../../00-current/现状基线.md) §5 第 30 条；产物/哈希见 [`per-so-catalog.md`](../../../30-supply-chain/per-so-catalog.md) / [`assets-digests.txt`](../../../30-supply-chain/assets-digests.txt)；
> 构建参数与产物哈希见 主仓 `tools/shaderc/README.md`。证据与排查记录见归档 [`shaderc-spv-full-export.md`](../../../90-archive/analysis/render/shaderc-spv-full-export.md)。

## 机制

- MC 26.4 的 `PipelineValidator.validateSPIRV` 走 **`org.lwjgl.util.shaderc.SPV`**（SPIRV-Tools 的 C API，`spv*`），不是 SPIRV-Cross 的 `spvc_*`；两者都从同一个 `libshaderc.so` 取符号。
- `SPV$Functions` 在类初始化时一次性解析 **55 个** `spv*` 函数；任何 missing 即抛 `NullPointerException: A required function is missing: …`（首现于 `spvContextCreate`）。
- 官方 x86-64 `lwjgl-shaderc` native 导出 **68 个** `spv*`。当前自编 `libshaderc.so` 导出集与官方一致（68 个），55 个 required 齐全。
- 修复前自编件只导出 53 个，缺 15 个：`spvSoftwareVersionString`、`spvSoftwareVersionDetailsString`（2 个 required）+ 5 个 `spvReducerOptions*` + 8 个 `spvFuzzerOptions*`；其中后 13 个是官方比 55 个 required 多出的非 required 导出。

## 构建契约

- 上游 `ref/shaderc/libshaderc/CMakeLists.txt` 以**静态** `SPIRV-Tools` 链接：shaderc 自身未引用的 C API 成员（`software_version.cpp`、reducer/fuzzer 对象）会被链接器丢弃。
- `tools/shaderc/build_shaderc_meow.sh` 在 shaderc 配置中对上述 15 个符号追加 `-Wl,--undefined=<symbol>`，强制拉入并导出；不改上游源码/依赖修订，只影响链接步骤。
- 构建后断言：`spv*` 导出 = 68；55 个 required 全在；`DT_NEEDED` 仅 `libc++_shared.so` / `libc.so`。
- `libspirv-cross.so`（`spvc_*`，169 个导出）是另一条 API、不参与此处；其 168 个 required 在随包件中完整。
- MC ≤26.3 不初始化 `SPV`；当前 68 个导出是旧 53 个的超集（补齐缺失的 15 个），向后兼容。

## 相关

- [`现状基线.md`](../../../00-current/现状基线.md) §5 第 13、30 条（26.4 适配）。
- 主仓 `tools/shaderc/README.md`、`tools/README.md`。
