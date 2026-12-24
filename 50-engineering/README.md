# 50-engineering — 工程手册（操作与编码细则）

> 定位：项目 meta 规范在 [`../00-current/工程与规范.md`](../00-current/工程与规范.md)；本目录是**按需查阅**的工程操作与编码细则，回答“具体怎么做”。
> - 当前事实/状态以 [`../00-current/现状基线.md`](../00-current/现状基线.md) 为准；产品设计与契约在 [`../20-design/`](../20-design/README.md)；依赖溯源在 [`../30-supply-chain/`](../30-supply-chain/README.md)。
> - 本目录只写**现行规则与操作**：不写日期、不写“实测/事故/教训”、不写旧口径。结论进 `现状基线`；证据/历史进 `20-design`、`30-supply-chain`、`90-archive` 或 git 历史。
> - 与 `工程与规范.md` 或 `现状基线.md` 冲突时，以 `工程与规范.md`（规则）/ `现状基线.md`（事实/状态）为准，并修正本目录对应条目。

## 索引

| 文档 | 什么时候看 | 主要内容 |
|---|---|---|
| [`代码结构与编码规范.md`](代码结构与编码规范.md) | 写/改 ArkTS、`entry` 代码，或确认模块放哪 | ets 目录树与解耦原则、命名、研究与官方文档、UI 极简、resource 字符串、V2 状态、`Repeat`、常量与设置存储指针、`TextInput.onSubmit`、窗口约定 |
| [`构建安装与设备.md`](构建安装与设备.md) | 构建 HAP/HSP、`tools/` 自编件、安装/升级/核对、`hdc` 连接、卸载模块 | 权限边界、两套 SDK、`devecocli` 构建、3 个上机包与顺序、`hdc` 连接、部署/核对、版本号与签名、旧 HSP 卸载、改动类型→动作矩阵 |
| [`可复现性标准.md`](可复现性标准.md) | 声称「可复现/逐字节一致」、改工具链/配方、更新台账前 | 适用范围、同环境口径、环境指纹、2/3 次 clean 重建 + `cmp` + 对随包件、环境纪元、禁止写法、与 `assets-digests.txt` 的关系 |
| [`协作与子agent.md`](协作与子agent.md) | 派子 agent、拆调研/实现任务、搜索/路径自查 | 并行分工、派活四件套、搜索范围纪律、绝对路径与 `stuffs/`、子 agent 交付、与拥有者边界 |

## 相关入口

- 项目 meta 规则：[`../00-current/工程与规范.md`](../00-current/工程与规范.md)
- 当前事实与验证状态：[`../00-current/现状基线.md`](../00-current/现状基线.md)
- 产品兼容/游戏目录契约：[`../20-design/launch/游戏目录兼容性.md`](../20-design/launch/游戏目录兼容性.md)
- 设置存储细节：[`../20-design/launch/实例设置存储-方案.md`](../20-design/launch/实例设置存储-方案.md)
- 自编件 SBOM/台账：[`../30-supply-chain/`](../30-supply-chain/README.md)
- 文档检查工具：[`../notes-tools/README.md`](../notes-tools/README.md)

## 维护约定

1. 操作规则变化：先改本目录对应手册（或 [`工程与规范.md`](../00-current/工程与规范.md) 的 meta 规则），再同步被它取代的文档。
2. 当前事实/状态变化：先改 `现状基线.md`，本目录只留规则/路径/操作，不复述状态值。
3. 改动后跑 `notes-tools` 三道检查（见根 [`README.md`](../README.md)）。
