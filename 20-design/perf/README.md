# 20-design / perf — 性能

本目录放**当前性能事实、调优通道、glthread / GL guard 机制与开放项**。

## 当前文档

- [性能现状与调优-总览.md](性能现状与调优-总览.md) — 基准与瓶颈模型、零重编调优通道、平台加速能力判定（OpenGTX / 超帧 / ABR / XEngine / QoS / 绑核）、Vulkan 性能差距与结论、开放候选与待探测项。
- [glthread-GL-guard-方案.md](glthread-GL-guard-方案.md) — Mesa glthread `tc_texture_subdata` staging 越界/竞态的 GL guard 补偿：接管方式、8 个贴图上传入口、`MEOW_GUARD_SYNC` 版本表、`MEOW_GL_QUADS` 与 smart preflush、失效安全与回滚、限制。

## 分析归档（非当前事实）

- [平台加速能力-调研.md](../../90-archive/analysis/perf/平台加速能力-调研.md) — 平台能力文档 / SDK 取证、马良 GLES 反模式、候选 A–F、探测清单。
- [性能实验台与glthread-结论.md](../../90-archive/analysis/perf/性能实验台与glthread-结论.md) — 基准、实验台、glthread 结论、历史候选。
- [QoS与绑核-实验报告.md](../../90-archive/analysis/perf/QoS与绑核-实验报告.md) — QoS / 绑核 A/B 与 CPU 拓扑实测。
- [Vulkan后端-性能瓶颈清单与实验计划.md](../../90-archive/analysis/perf/Vulkan后端-性能瓶颈清单与实验计划.md) — Vulkan 性能审计 B0–B10、实验 E0–E5、记录 1–19。
- [glthread崩溃-Bug报告.md](../../90-archive/analysis/perf/glthread崩溃-Bug报告.md) — 可提交上游的崩溃证据报告。
- [glthread-GL-guard-方案.md](../../90-archive/analysis/perf/glthread-GL-guard-方案.md) — GL guard 设计与实验/审查过程底稿。

上级索引见 [`README.md`](../README.md)；当前状态 / 限制以 [`现状基线.md`](../../00-current/现状基线.md)、[`已知限制与待解.md`](../../00-current/已知限制与待解.md) 为准。
