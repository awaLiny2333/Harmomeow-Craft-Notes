# 外部参考研究与排查方法论（归档）

> 已归档（2026-12-24 起归入 `90-archive/research/`；外部参考/分析记录，**非当前事实**。当前事实见 [`../../00-current/现状基线.md`](../../00-current/现状基线.md) 等现行文档。）

本目录是对 `ref/` 下参考**启动器**项目与通用排查方法的研究记录，仅供考古/参考，不随包、不构成现役设计依据：

- 项目研究：HomoLauncher / Amethyst / HMCL / Pojav 系对照、启动器目录模型与版本隔离、HOML 沙箱镜像。
- 本工程排查套路：原生崩溃排查方法论与仪器手册。

原 `10-research/` 整目录迁入本目录；更早的外部研究（`hmcl.md`、`三项目对比-早期快照.md`、`homl-sandbox-mirror.md`）也归入本目录。各篇保留原文与当时日期；正文未改写。

| 文件 | 内容 |
|---|---|
| [`原生崩溃排查-方法论与复盘.md`](原生崩溃排查-方法论与复盘.md) | 本工程崩溃排查套路：速查顺序 / 平台与工具链事实 / 物证判读（含三类良性噪声）/ A/B 纪律 / 规避工程 / 复盘与坑清单 |
| [`原生崩溃排查-仪器手册.md`](原生崩溃排查-仪器手册.md) | 探针 / 调试设计 / 手段 / 用法（工具手册，不是结论） |
| [`启动器目录模型与版本隔离.md`](启动器目录模型与版本隔离.md) | 各启动器 `.minecraft` 目录模型、版本隔离与安装流程（HMCL 源码 + PCL 磁盘实证） |
| [`hmcl-存储模型.md`](hmcl-存储模型.md) | HMCL 参考：架构总览 + 数据/配置持久化模型（源码级） |
| [`homolauncher.md`](homolauncher.md) | HomoLauncher（鸿蒙版 Pojav）深度分析 |
| [`amethyst.md`](amethyst.md) | Amethyst-Android 深度分析（模块 / JNI / 双 VM / JVM 启动 / GLFW / EGL / 输入 / 驱动） |
| [`pojav系-启动渲染对照.md`](pojav系-启动渲染对照.md) | Pojav 系跨项目对照：启动链 + 渲染/surface + 驱动映射 |
| [`hmcl.md`](hmcl.md) | HMCL 旧类名体系（`Version`/`DefaultLauncher`）深度分析，仅历史参考 |
| [`三项目对比-早期快照.md`](三项目对比-早期快照.md) | 三项目横向对比 + 早期迁移路线建议（未采用） |
| [`homl-sandbox-mirror.md`](homl-sandbox-mirror.md) | HOML el2 沙箱镜像结构快照（镜像已删除，留档） |

> 现役设计 / 机制 / 排查结论见 [`../../00-current/`](../../00-current/README.md) 与 [`../../20-design/`](../../20-design/README.md)；本项目分析/取证/复盘见 [`../analysis/`](../analysis/README.md)。
