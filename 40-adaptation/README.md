# 鸿蒙环境适配与魔改（OHOS Adaptation & Patches）

> 定位：为了在鸿蒙沙箱 / 系统限制下跑通 MC，对第三方依赖或自研代码所做的**当前有效适配与魔改**。
> 与 [`../30-supply-chain/`](../30-supply-chain/README.md)（依赖来源 / 分级 / 是否可控）互补：这里讲当前改了什么、怎么工作、怎么构建与验证。
> 结论/现状以 [`现状基线.md`](../00-current/现状基线.md) 为准；当前限制以 [`已知限制与待解.md`](../00-current/已知限制与待解.md) 为准。

## 索引

| 主题 | 文档 | 当前要点 |
|---|---|---|
| oshi CPU 信息 | [`oshi-cpu-info.md`](oshi-cpu-info.md) | F3 CPU `<unknown>` → `20x KirinX90`；rawfile `oshi-overrides/` 11 个自编 jar + `manifest.txt`；覆盖 MC 1.15.x–1.16.x（legacy oshi 1.1）、1.17–26.3（`oshi-core` 5.7.4–6.9.0）、26.4（OSHI 7.7.2 FFM `oshi-common`） |
| OpenAL Soft 自编 | [`openal-ohos.md`](openal-ohos.md) | `libopenal.so` = OpenAL Soft 1.24.3 + OHOS 移植 + 自研 OHAudio 默认后端；导出 `ALC_SOFT_system_events`；OpenSL 回退 dynload IID 符号已修 |
| OHAudio 后端 | [`ohaudio-backend.md`](ohaudio-backend.md) | 默认后端；FAST 开（48kHz / S16 / 10ms 回调 / 20ms 缓冲）；系统路由延迟 ≈25ms 为应用层天花板 |
| FreeType 自编 | [`freetype-ohos.md`](freetype-ohos.md) | `libfreetype.so` = 原版 FreeType 2.15.0（无源码改动，zlib only；安全升级） |
| JNA native 随包 | [`jna-ohos.md`](jna-ohos.md) | `libjnidispatch.so` = JNA 5.15.0 native（ABI 7.0.2，`tools/jna/`）；MC 26.4 启动期硬加载 |

以上 5 篇的**原决策 / 取证记录**（含历史版本、失败尝试与实验过程）已归档至 [`../90-archive/analysis/adaptation/`](../90-archive/analysis/adaptation/)；本目录只保留当前事实。已退役的 `launcher.jar` 自编重建归档于 [`launcher-rebuild.md`](../90-archive/analysis/project/launcher-rebuild.md)。

## 约定

1. 每篇只写当前适配事实：改了什么、当前机制与数据流、分发路径、构建 / 验证入口、版本范围、当前限制；历史与取证进 archive。
2. 补丁（`.patch`）与构建脚本放主仓 `tools/`；notes 只记录设计与结论，不复制大段代码。
3. 用户 `.minecraft` / 用户数据 **零改动**是硬约束；覆盖走 app 自己的 staging 缓存或随包 rawfile。
4. 无覆盖件 / 无补丁的版本必须**优雅降级**（回到原状，不崩）。
