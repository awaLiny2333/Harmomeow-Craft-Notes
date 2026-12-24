# 20-design / storage — 存储（游戏目录 / 运行目录 / 设置）

本目录放**磁盘布局与存储契约**：与 HMCL 的双向兼容/写入边界、运行目录与缓存布局、实例级与全局设置存储。

- [游戏目录兼容性-契约.md](游戏目录兼容性-契约.md) — **HMCL 双向兼容契约**：验收判据、安装期/启动期/私有状态的写入边界、共享语义字段、适配只在我们这一侧、明确不做清单。
- [运行目录与缓存-方案.md](运行目录与缓存-方案.md) — 沙箱缓存 `<cacheDir>`（`mc-cp` / `mc-run` / 安装器工作目录）与游戏根 `<gameRoot>` 的两块磁盘布局、`<key>-<id>` 命名、逐目录职责、清除缓存范围与自证方法。
- [实例设置存储-方案.md](实例设置存储-方案.md) — 设置文件化契约：逐版本 `<gameRoot>/versions/<id>/.hmmcraft/instance-settings.json` + 应用级 `filesDir/meow-settings/{app-settings,accounts,touch-controls}.json`；`global` 段字段/默认值/稀疏/底稿合并/导出；`format: 1`。

## 相关

- Forge 安装写入边界：[`../install/Forge-1.13及以上-方案.md`](../install/Forge-1.13及以上-方案.md)
- 版本隔离等定案：[`../launch/决策与不变量.md`](../launch/决策与不变量.md)

上级索引见 [`../README.md`](../README.md)。
