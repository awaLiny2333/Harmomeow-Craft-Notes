# 20-design / install — 安装与下载

本目录放**应用内安装**的设计与契约：四类安装链、Forge ≥1.13 安装/启动方案、下载原语可靠性与安装进度聚合。

- [安装链-总览.md](安装链-总览.md) — **四类应用内安装**（原版 / Fabric / Forge / NeoForge）的入口 / 判型 / 产物形态 / 幂等 / 失败诊断；Forge 判型 = client processor 数。
- [Forge-1.13及以上-方案.md](Forge-1.13及以上-方案.md) — **Forge ≥1.13 的世代机制与安装/启动定案**：四世代形态、`spec` 与 client processor 数判型、processor 链（内嵌 `maven/**` / `outputs` 幂等 / `mergeModules` / `DOWNLOAD_MOJMAPS`）、真树 classpath 与直启、JRE 档位与 1.17–1.17.1 决策、支持范围与边界。
- [下载器-可靠性方案.md](下载器-可靠性方案.md) — 下载原语的结算契约（恰好 settle 一次 / 2xx + body 完成证明 / 零拷贝写盘 / 本地 I/O 失败终止候选 / 空闲看门狗）与批量失败语义。
- [安装进度-聚合方案.md](安装进度-聚合方案.md) — 16 并发下的批次字节口径（`bytesDone` / `bytesTotal` / 未知大小项 / 重试回落）、全局节流、进度条与字节行呈现。

## 相关

- 启动路由：[`../launch/启动链-总览.md`](../launch/启动链-总览.md)
- JRE / 工具 JVM 载体 / 平台伪装 / ASM：[`../runtime/环境与载体-方案.md`](../runtime/环境与载体-方案.md)
- 安装写入边界与 HMCL 兼容：[`../storage/游戏目录兼容性-契约.md`](../storage/游戏目录兼容性-契约.md)
- 归档：[`../../90-archive/analysis/launch/`](../../90-archive/analysis/launch/)

上级索引见 [`../README.md`](../README.md)。
