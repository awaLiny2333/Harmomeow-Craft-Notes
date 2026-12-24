# libshaderc：导出 SPIRV-Tools C API 全量符号（MC 26.4 的 SPV 校验）

> 已归档（2026-12-24；分析/历史记录，非当前事实。当前事实见 [shaderc-spv-full-export](../../../20-design/render/shaderc/SPV全量导出-契约.md)。）

> 机制 / 构建档。当前状态与验收见 [`../../00-current/现状基线.md`](../../../00-current/现状基线.md) §5 第 30 条；
> 构建参数与产物哈希见 主仓 `tools/shaderc/README.md`。

## 现象

MC 26.4 在 `Initializing game` 阶段、GL 设备创建之后，着色器管线预编译会调用
`PipelineValidator.validateSPIRV`，首次进入
`org.lwjgl.util.shaderc.SPV.spvContextCreate` 时抛：

```
java.lang.ExceptionInInitializerError
  at org.lwjgl.util.shaderc.SPV.spvContextCreate(SPV.java:447)
  at com.mojang.renderpearl.frontend.shaders.PipelineValidator.validateSPIRV(...)
Caused by: java.lang.NullPointerException: A required function is missing: spvSoftwareVersionString
  at org.lwjgl.system.APIUtil.requiredFunctionMissing(APIUtil.java:149)
  at org.lwjgl.util.shaderc.SPV$Functions.<clinit>(SPV.java:33)
```

MC 26.3 不进入该路径，因此此前随包的 `libshaderc.so` 从未触发这一问题。

## 根因

- `org.lwjgl.util.shaderc.SPV` 绑定的是 **SPIRV-Tools 的 C API**（`spv*`），不是 SPIRV-Cross 的
  `spvc_*`。它通过 `Configuration.SPIRV_TOOLS_LIBRARY_NAME` / `Shaderc::getLibrary` 取库；
  在本工程里就是同一个 `libshaderc.so`（官方 `lwjgl-shaderc` native 也如此，jar 内只带
  `libshaderc.so`）。
- LWJGL 的 `SPV$Functions` 在类初始化时一次性解析 **55 个** `spv*` 函数。官方 x86-64
  `libshaderc.so` 实际导出 **68 个** `spv*`；我们自编件只导出 **53 个**，缺 15 个：
  `spvSoftwareVersionString`、`spvSoftwareVersionDetailsString`、5 个 `spvReducerOptions*`、
  8 个 `spvFuzzerOptions*`。
- 缺因不是上游版本不匹配（shaderc / SPIRV-Tools 钉版与官方 LWJGL 3.4.3 相同），而是
  `ref/shaderc/libshaderc/CMakeLists.txt` 以 **静态** `SPIRV-Tools` 链接：链接器只从静态库拉取 shaderc
  自身引用的成员，`software_version.cpp`、reducer/fuzzer 的 C API 对象没有引用者，于是被丢弃。
- 官方 LWJGL native 的导出集包含这些函数；我们的产物在「只供 `Shaderc` 使用」时看不出区别，
  一旦 26.4 走 `SPV` 类就暴露。

## 补丁

在 `tools/shaderc/build_shaderc_meow.sh` 的 shaderc 配置里，对上述 15 个符号追加
`-Wl,--undefined=<symbol>`（等价于 `-u`），强制链接器把对应静态库成员拉进来并导出：

```sh
for sym in $SPV_FORCED_SYMBOLS; do
  SPV_LINK_FLAGS="$SPV_LINK_FLAGS -Wl,--undefined=$sym"
done
cmake ... -DCMAKE_SHARED_LINKER_FLAGS="$SPV_LINK_FLAGS"
```

- 不改上游源码，不改依赖修订；只影响 shaderc 的链接步骤。
- 构建后验证：68 个 `spv*` 导出，与官方 x86-64 native 的集合一致；`SPV.java` 的 55 个
  required 全部存在；`DT_NEEDED` 仍只有 `libc++_shared.so` / `libc.so`。
- `libspirv-cross.so`（`spvc_*`，169 个导出）是另一条 API，未参与此处；其 required 集
  168 个在旧件中已完整。

## 版本范围

- MC 26.4：`PipelineValidator` 走 `SPV`，要求 68 个 `spv*` 的完整集合（至少 55 个
  required）。
- MC ≤ 26.3：不初始化 `SPV`；旧 53 个 `spv*` 的 `libshaderc.so` 也能启动，但升级到新件
  向后兼容（导出集合是旧件的超集）。

## 复现 / 证据

- 崩溃现场：工作区根 `stuffs/test-fabric/versions/26.4/crash-reports/crash-2026-12-15_19.06.09-client.txt`
  （以及 `logs/latest.log` 里 `Created window using SDL video driver: ohos` 之后、加载 UI shader 处）。
- 官方导出对照：`lwjgl-shaderc:3.4.3-mojang:natives-linux` 的 x86-64 `libshaderc.so`
  导出 68 个 `spv*`；我们重建后逐一比对无差异。
- 构建：工作区根 `sh Harmomeow-Craft-Launcher/tools/shaderc/rebuild_for_meowcraft.sh`
  （或 `build_shaderc_meow.sh --only shaderc`）；当前件的 size / sha / 复现记录在
  `tools/shaderc/README.md`。
- 上机判定点：26.4 应越过 `SPV.spvContextCreate`，继续进入主菜单并可进世界；当前状态以
  [`../../00-current/现状基线.md`](../../../00-current/现状基线.md) §5 第 30 条为准。

## 相关

- [`../../20-design/render/shaderc/SPV全量导出-契约.md`](../../../20-design/render/shaderc/SPV全量导出-契约.md)。
- [`../../00-current/现状基线.md`](../../../00-current/现状基线.md) §5 第 13、30 条。
- 主仓 `tools/shaderc/README.md`、`tools/README.md`。
