# 20-design / lwjgl — LWJGL 自编与世代管理

本目录放 **LWJGL 的源码级自编与世代管理**（现代 LWJGL3 单代 + legacy LWJGL2）的当前事实。

## 当前文档

- [LWJGL3世代管理-方案.md](LWJGL3世代管理-方案.md) — **现代单代 3.4.3**：单代机制、5 个 3.4.x 兼容 shim、native 命名与两处锁步、`EXTRAS_VERSION`、随包组成与可复现性。
- [LWJGL2自编-方案.md](LWJGL2自编-方案.md) — legacy `liblwjgl.so`（服务 MC 1.6.x–1.12.2）的构建链、native 复用/重写、与 Java 侧的硬契约、环境开关与已知边界。

## 分析归档（非当前事实）

- [LWJGL2-legacy适配-复盘.md](../../90-archive/analysis/lwjgl/LWJGL2-legacy适配-复盘.md) — legacy LWJGL2 适配全过程复盘（上游/构建/魔改/验收证据）。
- 两个当前文档的分析/历史底稿也在 [90-archive/analysis/lwjgl/](../../90-archive/analysis/lwjgl/)（同名归档版本）；更早的阶段记录见 [90-archive/](../../90-archive/README.md)。

上级索引见 [`README.md`](../README.md)；当前状态/验收以 [`现状基线.md`](../../00-current/现状基线.md) 为准。
