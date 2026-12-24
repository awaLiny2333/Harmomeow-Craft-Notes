# 20-design / launch — 启动

本目录只放**启动侧**：版本/加载器走哪条启动路径、启动器定案与不变量、术语、账户。所有非归档文档只写**当前确定的事实、契约与边界**。

- [启动链-总览.md](启动链-总览.md) — **某个 MC 版本 + 加载器该走哪条路、为什么、判据落在哪个函数**：三条切轴（LWJGL 切 1.13 / GL 切 1.17 / 窗口层切 26.3）+ 三个分流问题（classpath 三态 `flat` / `real-tree` / `ordered` · 是否直启加载器主类 · JRE 档）；原版 / Forge 四代 / NeoForge / Fabric 逐代给主类、classpath、JRE、关键坑；含总表、判据落点索引、常见误判速查。
- [决策与不变量.md](决策与不变量.md) — **定案（含"为什么"）/ 机制不变量 / 边界**；含 `.minecraft` 目录管理、窗口记忆、ArkTS 踩坑、共享状态、版本识别、LWJGL 单代、版本隔离、输入、全屏、主题、显示缩放、JRE 数据门、启动器功能、随包 jar MANIFEST、失焦暂停、剪贴板、grab / 指针不变量、**另起 JVM 必带平台伪装**。
- [术语与定义.md](术语与定义.md) — **专业名词的唯一权威**：`classpath` 三态（`flat` / `real-tree` / `ordered`）/ `slim`、加载器与世代、启动参数机制、安装链（`processor` / `spec` / `outputs` 幂等 …）、渲染 / 环境术语；每词条按"定义 → 形式化 → 如何观测 → 为什么这样 → 易混点 → 落点"六段给出，另附**三态判据真值表**与**代号对照表**。
- [账户系统-方案.md](账户系统-方案.md) — 离线账户 + 微软正版登录（`MSA Device Code → XBL → XSTS → login_with_xbox`）；账户模型/持久化；`MS_CLIENT_ID` 需用户自填 Azure 公有客户端；启动硬门槛与续期契约。

## 跨模块

- **安装 / 下载 / 安装进度 / Forge ≥1.13 安装与启动方案** → [`../install/`](../install/README.md)
- **JRE / 工具 JVM / 平台伪装 / ASM / JVM 编码** → [`../runtime/`](../runtime/README.md)
- **游戏目录兼容契约 / 运行目录与缓存 / 实例与全局设置存储** → [`../storage/`](../storage/README.md)
- 分析 / 取证 / 历史记录 → [`../../90-archive/analysis/launch/`](../../90-archive/analysis/launch/)

上级索引见 [`../README.md`](../README.md)。
