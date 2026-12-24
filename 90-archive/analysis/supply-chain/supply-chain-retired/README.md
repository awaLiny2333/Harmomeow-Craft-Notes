> 已归档（2026-09-15）：历史档，非现状；现行结论见 [`../../30-supply-chain/provenance-master.md`](../../../../30-supply-chain/provenance-master.md)。

# 供应链已退役 / 已剔除档案（非现状）

> 这些部件已从随包剔除、或方案已否决，留档仅为可追溯。
> **现状以 [`../../30-supply-chain/`](../../../../30-supply-chain) 为准**（provenance-master / per-so-catalog / assets-digests）。

| 档案 | 主题 | 结论 |
|---|---|---|
| [`patchjna-agent.md`](patchjna-agent.md) | HOML 定制 `-javaagent` 字节码替换器解剖 | 已退役（A/B 实测不影响游戏） |
| [`jna-analysis.md`](jna-analysis.md) | JNA / libjnidispatch 自编 vs 摘除调研 | 定案：摘除 `libjnidispatch.so`（不自编） |
| [`jna-selfbuild-recipe.md`](jna-selfbuild-recipe.md) | JNA native 自编全栈配方（PoC 已验证） | 未采用（决定摘除而非自编） |

> **后记（2026-12-15）**：JNA native 因 MC 26.4 的启动期 `NativeLibrariesBootstrap.loadJNA()` 硬加载而**复归**随包（JNA 5.15.0，ABI 7.0.2；最初复用本仓留的 PoC 完成首次验证，同日已收编并换装为 `tools/jna` 配方产物）。上表 JNA 的两条「摘除 / 未采用」结论只对应 2026-09-09–2026-12-15 的历史；现行事实见 [`../../40-adaptation/jna-ohos.md`](../../../../40-adaptation/jna-ohos.md) 与 [`../../30-supply-chain/per-so-catalog.md`](../../../../30-supply-chain/per-so-catalog.md) §B。
