# 依赖与 .so 溯源（Supply Chain）

| 文件 | 内容 |
|---|---|
| [`provenance-master.md`](provenance-master.md) | 当前资产总表 + 来源 / 分级 / 收编状态 + 构建入口（**唯一权威**） |
| [`per-so-catalog.md`](per-so-catalog.md) | 当前 67 个随包 so 名录（`meowjre` 29 + `meowjrelegacy` 25 + `meowlwjgls` 13） |
| [`assets-digests.txt`](assets-digests.txt) | 当前校验和（SBOM 基线 / 台账；只增改由维护流程负责） |

命名与状态以 [`现状基线.md`](../00-current/现状基线.md) 为准；当前限制以 [`已知限制与待解.md`](../00-current/已知限制与待解.md) 为准。

历史 / 分析归档：
- [`../90-archive/analysis/supply-chain/`](../90-archive/analysis/supply-chain/)：总表与逐 so 名录的完整原篇（含版本演进与取证）、BiSheng（毕昇）hnp 嵌入试验记录（结论：不可嵌入，当前 JRE 家族 = OpenJDK 26 + Temurin 8）；
- [`../90-archive/analysis/supply-chain/supply-chain-retired/`](../90-archive/analysis/supply-chain/supply-chain-retired/README.md)：已退役件与历史评估（JNA 摘除评估、patchjna、早期自编配方等）。
