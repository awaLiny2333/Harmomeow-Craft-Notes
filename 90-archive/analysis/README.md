# 分析 / 历史归档（analysis/）

> 已归档（2026-12-24 起分类）：本目录是**分析、取证、复盘、历史方案**归档，**不是当前事实**；当前事实见 [`../../00-current/现状基线.md`](../../00-current/现状基线.md) 等现行文档。
> 本轮从非 archive 区迁入的分析/取证/复盘，与更早的历史方案/调查一起按领域归入本目录。正文未改写；新归档文档顶部有归档说明与现行指针。

## launch/ — 启动 / 安装 / JVM / 加载器 / classpath / 账户与设置等历史方案与取证

| 文件 | 标题 |
|---|---|
| [`launch/Fabric安装-方案.md`](launch/Fabric安装-方案.md) | Fabric 安装方案（下载面板选 loader → 装单实例） |
| [`launch/Fabric支持-改动方案.md`](launch/Fabric支持-改动方案.md) | Fabric（mod loader）支持改动方案 —— 双形态（inheritsFrom + patches）落地设计 |
| [`launch/Fabric支持-调研.md`](launch/Fabric支持-调研.md) | Fabric（mod loader）支持调研 —— HMCL 机制 + 我们的改动面 |
| [`launch/Forge-1.13及以上-调研与方案.md`](launch/Forge-1.13及以上-调研与方案.md) | Forge 1.13 及以上（新格式安装器世代）支持 — 调研与方案 |
| [`launch/Forge-1.13至1.20.1-安装实施方案.md`](launch/Forge-1.13至1.20.1-安装实施方案.md) | Forge 1.13–1.20.1 应用内安装实施方案（方案 B：Forge 与 NeoForge 安装办法分开） |
| [`launch/Forge-splash-崩溃根因与共享上下文修复.md`](launch/Forge-splash-崩溃根因与共享上下文修复.md) | Forge splash 崩溃根因与共享上下文修复（2026-09-29） |
| [`launch/Forge支持-改动方案.md`](launch/Forge支持-改动方案.md) | Forge 支持改动方案（草案 1）—— 复用 NeoForge 通道 + 两形态安装 + 三代际启动 |
| [`launch/Forge支持-调研.md`](launch/Forge支持-调研.md) | Forge 支持调研 —— HMCL 的版本面/下载源 + 两形态安装链 + 盘上格式（证据存档） |
| [`launch/NeoForge安装链-逐行取证.md`](launch/NeoForge安装链-逐行取证.md) | HMCL NeoForge/Forge 安装链逐行取证（A 线） |
| [`launch/NeoForge支持-改动方案.md`](launch/NeoForge支持-改动方案.md) | NeoForge 支持改动方案（修订 5）—— 自研编排（对齐 HMCL）+ 无窗 UIAbility 载体 + **三形态实机打通** |
| [`launch/NeoForge支持-调研.md`](launch/NeoForge支持-调研.md) | NeoForge 支持调研 —— HMCL 三链 + 真 installer 解剖 + 我方现状（证据存档） |
| [`launch/NeoForge无JVM安装-可行性与取证.md`](launch/NeoForge无JVM安装-可行性与取证.md) | NeoForge「不跑 JVM」安装的可行性与取证（B 线） |
| [`launch/classpath形态-真树与平铺-决策情报.md`](launch/classpath形态-真树与平铺-决策情报.md) | classpath 形态：真 maven 树 vs 平铺 — 决策情报（2026-09-30） |
| [`launch/jvm-step1.md`](launch/jvm-step1.md) | Step1 打通记录：JVM(JLI_Launch) 在 app 进程内启动 |
| [`launch/pojavexec-war/01-amethyst-source-map.md`](launch/pojavexec-war/01-amethyst-source-map.md) | 01 · Amethyst pojavexec 源码全景（编译单元级） |
| [`launch/pojavexec-war/02-interface-contract.md`](launch/pojavexec-war/02-interface-contract.md) | 02 · 自研 libpojavexec 接口契约（替换 HOML 版必须满足的符号面） |
| [`launch/pojavexec-war/03-ohos-compile.md`](launch/pojavexec-war/03-ohos-compile.md) | 03 · OHOS NDK 编译可行性（工具链 / 头文件 / 链接 / Android→OHOS 对照） |
| [`launch/pojavexec-war/04-feasibility-plan.md`](launch/pojavexec-war/04-feasibility-plan.md) | 04 · 可行性结论 + 移植/编译规划（pojavexec 大战路线图） |
| [`launch/pojavexec-war/05-abi-forensics.md`](launch/pojavexec-war/05-abi-forensics.md) | 05 · homl_bridge → pojav_environ ABI 取证（drop-in 二进制兼容红线） |
| [`launch/pojavexec-war/06-m0-smoke.md`](launch/pojavexec-war/06-m0-smoke.md) | 06 · M0 冒烟编译结果（✅ 通过） |
| [`launch/pojavexec-war/07-render-window-handshake.md`](launch/pojavexec-war/07-render-window-handshake.md) | 07 · HOML 渲染窗口握手真相（谁写 env+0x000） |
| [`launch/pojavexec-war/08-m1-dropin.md`](launch/pojavexec-war/08-m1-dropin.md) | 08 · M1 移植 + M2 Drop-in 验证（✅ 1.21.10 实机跑通） |
| [`launch/pojavexec-war/09-experience-and-ideas.md`](launch/pojavexec-war/09-experience-and-ideas.md) | 09 · pojavexec 大战：全经历 + 想法落盘（2026-09-07~08） |
| [`launch/pojavexec-war/10-m3-close-resize-plan.md`](launch/pojavexec-war/10-m3-close-resize-plan.md) | 10 · M3 关窗 + resize：可执行实现规格（调研定稿） |
| [`launch/pojavexec-war/11-m3-done.md`](launch/pojavexec-war/11-m3-done.md) | 11 · M3 达成：关窗退出 + 实时 resize + 独立进程（2026-09-08 实机 ✅） |
| [`launch/pojavexec-war/12-input-forwarding-spec.md`](launch/pojavexec-war/12-input-forwarding-spec.md) | 12 · 输入透传（B：全自研链路 + 摘 homl_bridge）实现规格 |
| [`launch/pojavexec-war/13-ime-native-spec.md`](launch/pojavexec-war/13-ime-native-spec.md) | 13 · 中文输入：隐形 IME（native 手感）规格 |
| [`launch/pojavexec-war/14-input-ime-status.md`](launch/pojavexec-war/14-input-ime-status.md) | 14 · 输入透传 + 隐形 IME：实现与已知限制（2026-09-08 实机定稿） |
| [`launch/pojavexec-war/15-stage-b-remove-homl-bridge.md`](launch/pojavexec-war/15-stage-b-remove-homl-bridge.md) | 15 · Stage B：摘除 libhoml_bridge.so + libdriver_helper.so（2026-09-08） |
| [`launch/pojavexec-war/16-stage-c-pojav-rename.md`](launch/pojavexec-war/16-stage-c-pojav-rename.md) | 16 · Stage C：pojavexec → meowcraftbridge 全链改名（2026-09-08） |
| [`launch/pojav桥启动.md`](launch/pojav桥启动.md) | Pojav 桥启动打通记录（MC 1.21.10 真机跑通） |
| [`launch/下载器-可靠性方案.md`](launch/下载器-可靠性方案.md) | 下载器可靠性方案（下载原语收尾 + 批量中断 + 零拷贝写盘） |
| [`launch/决策与不变量-已作废方案与早期记录.md`](launch/决策与不变量-已作废方案与早期记录.md) | 决策与不变量 — 已作废方案、被否决落点与早期记录 |
| [`launch/原版安装-方案.md`](launch/原版安装-方案.md) | 原版版本安装与下载方案（原版 / 无 mod） |
| [`launch/多JRE共存-方案.md`](launch/多JRE共存-方案.md) | 多 JRE 共存方案（草案 1）—— 第二套 el1 命名空间 + 按版本择 JRE |
| [`launch/安装期JVM载体-调研.md`](launch/安装期JVM载体-调研.md) | 安装期「无感」JVM 载体调研 —— JVM 到底绑什么 / native 子进程 vs 无窗 UIAbility（证据存档） |
| [`launch/安装进度-聚合方案.md`](launch/安装进度-聚合方案.md) | 安装进度聚合方案（批量字节 + 进度条） |
| [`launch/实例设置存储-方案.md`](launch/实例设置存储-方案.md) | 实例设置与应用级全局设置存储：文件化方案 |
| [`launch/术语与定义.md`](launch/术语与定义.md) | 术语与定义：启动链 / 安装链 |
| [`launch/桌面标准启动链路-对照.md`](launch/桌面标准启动链路-对照.md) | 标准桌面平台启动链路（以原版 release 1.21.10 为准） |
| [`launch/账户系统-设计与进度.md`](launch/账户系统-设计与进度.md) | 账户系统：离线账户 + 微软（正版）登录（研究/设计） |

## render/ — 渲染链、GLFW、SDL3、Vulkan、gl4es 与相关修复的取证/复盘/差异分析

| 文件 | 标题 |
|---|---|
| [`render/1.16.5-QUADS与Sodium修复.md`](render/1.16.5-QUADS与Sodium修复.md) | 1.15.x / 1.16.x 的 GL_QUADS 兼容与 gl4es Sodium 修复 |
| [`render/1.21.1-崩溃-两条链与随包规避.md`](render/1.21.1-崩溃-两条链与随包规避.md) | 1.21.1 崩溃：两条独立链 + 随包规避（2026-09-16 定案） |
| [`render/GL33到GLES32-后端-方案.md`](render/GL33到GLES32-后端-方案.md) | GL 3.2/3.3 core → GLES 3.2 后端（一份 `libgl4es.so` 通吃 MC 1.6.x–1.21.x）——方案 |
| [`render/GLFW净室桥-设计.md`](render/GLFW净室桥-设计.md) | 净室 lwjgl GLFW stub + 桥（去 Pojav/LGPL） |
| [`render/GL能力屏蔽-规范.md`](render/GL能力屏蔽-规范.md) | GL 能力屏蔽：接口与操作规范 |
| [`render/MC26.x渲染栈-差异分析.md`](render/MC26.x渲染栈-差异分析.md) | 26.x 渲染栈差异（相对 ≤1.21；glthread 崩溃的候选放大器） |
| [`render/GL4ES-26.2-glthread-根因与提案.md`](render/GL4ES-26.2-glthread-根因与提案.md) | GL4ES 在 26.2 的 glthread 启动期 SIGSEGV：用户实机（关 glthread 可玩）、GL guard 边界、Mesa 根因与四条提案 |
| [`render/SDL3适配-复盘.md`](render/SDL3适配-复盘.md) | 26.3(SDL) 适配全过程复盘 + 与 GLFW 那次对照 |
| [`render/26.4.1-Vulkan-Iris光影包-实测.md`](render/26.4.1-Vulkan-Iris光影包-实测.md) | 26.4.1 Vulkan + Iris 光影包实测（默认设置：BSL/MakeUp 渲染；Complementary 被禁用；Bliss 崩溃） |
| [`render/Vulkan后端-取证存档.md`](render/Vulkan后端-取证存档.md) | Vulkan 后端取证存档（设备事实 · 方法 · 读数） |
| [`render/Vulkan后端-实现与原理.md`](render/Vulkan后端-实现与原理.md) | MC 原生 Vulkan 后端在本机跑通的原理 |
| [`render/Vulkan后端-跟进与结案.md`](render/Vulkan后端-跟进与结案.md) | MC 26.2+ Vulkan 图形后端跟进（可复现取证 + 结论） |
| [`render/gl4es-glGetBooleanv能力查询修复.md`](render/gl4es-glGetBooleanv能力查询修复.md) | gl4es：`glGetBooleanv` 桌面能力查询修复（Sodium 1.16.5 雾缺失） |
| [`render/gl4es固定管线雾-取证与修复.md`](render/gl4es固定管线雾-取证与修复.md) | gl4es 固定管线雾：OptiFine「Fog: Fast」画面坏（2026-09-29，第二轮取证·**含对第一轮结论的推翻**） |
| [`render/gl4es纹理mipmap-MAX_LEVEL修复.md`](render/gl4es纹理mipmap-MAX_LEVEL修复.md) | gl4es FPE：`GL_TEXTURE_MAX_LEVEL` 与 mipmap 完整性修复（2026-12-24） |
| [`render/legacy渲染-gl4es-落地方案.md`](render/legacy渲染-gl4es-落地方案.md) | ≤1.16 legacy 正确渲染：GLES + gl4es 路线可行性（2026-09-11 调研） |
| [`render/shaderc-spv-full-export.md`](render/shaderc-spv-full-export.md) | libshaderc：导出 SPIRV-Tools C API 全量符号（MC 26.4 的 SPV 校验） |
| [`render/渲染迁移评估/01-current-render-chain.md`](render/渲染迁移评估/01-current-render-chain.md) | 01 - 当前渲染链测绘（子 agent 原始情报） |
| [`render/渲染迁移评估/02-surfaceholder-docs.md`](render/渲染迁移评估/02-surfaceholder-docs.md) | 02 - OH_ArkUI_SurfaceHolder 官方文档调研（子 agent 原始情报） |
| [`render/渲染迁移评估/03-sdk-header-facts.md`](render/渲染迁移评估/03-sdk-header-facts.md) | 03 - 本地 SDK 头文件实证（子 agent 原始情报） |
| [`render/渲染迁移评估/04-stage-a-window-producer-refactor-plan.md`](render/渲染迁移评估/04-stage-a-window-producer-refactor-plan.md) | 04 - 阶段 A 备用计划：窗口生产者可插拔（纯重构，零行为变化） |
| [`render/渲染迁移评估/05-opengtx-feasibility.md`](render/渲染迁移评估/05-opengtx-feasibility.md) | 05 - OpenGTX 可行性实证：2in1 设备确定不支持（零代码结案） |
| [`render/渲染迁移评估/06-cross-layer-timing-evidence.md`](render/渲染迁移评估/06-cross-layer-timing-evidence.md) | 跨层精确时序（证据存档：launchJvm / 线程 / want / glguard） |
| [`render/渲染链-结论.md`](render/渲染链-结论.md) | 渲染链测绘 & SurfaceHolder 迁移评估（结论） |
| [`render/系统OpenGL-关键发现.md`](render/系统OpenGL-关键发现.md) | 关键发现：鸿蒙系统原生提供桌面 OpenGL（路线重大更新） |
| [`render/鸿蒙OpenGL渲染-早期研究.md`](render/鸿蒙OpenGL渲染-早期研究.md) | 鸿蒙 PC 上的 OpenGL ES 渲染技术梳理 |
| [`render/鸿蒙启动渲染-早期构想.md`](render/鸿蒙启动渲染-早期构想.md) | 鸿蒙启动 + 渲染可行设计构想 |

## lwjgl/ — LWJGL2/3 自编与世代的历史记录

| 文件 | 标题 |
|---|---|
| [`lwjgl/LWJGL2-legacy适配-复盘.md`](lwjgl/LWJGL2-legacy适配-复盘.md) | LWJGL2 legacy（MC 1.6.x–1.12.2）OHOS 适配复盘 |
| [`lwjgl/LWJGL2自编-方案.md`](lwjgl/LWJGL2自编-方案.md) | LWJGL2 OHOS 自编方案（MC 1.6.x–1.12.2 legacy） |
| [`lwjgl/LWJGL3世代管理-方案.md`](lwjgl/LWJGL3世代管理-方案.md) | LWJGL 世代管理方案（现役：现代单代 3.4.3） |
| [`lwjgl/LWJGL3单代收敛-决策依据.md`](lwjgl/LWJGL3单代收敛-决策依据.md) | LWJGL3 并代可行性：两代 → 单代（只留 3.4.3，丢掉 3.3.3） |
| [`lwjgl/LWJGL3自编-阶段1历史.md`](lwjgl/LWJGL3自编-阶段1历史.md) | lwjgl.jar + LWJGL 原生三件套 自编方案 |

## input/ — 输入（鼠标/触屏/键盘）的历史方案、调查与取证

| 文件 | 标题 |
|---|---|
| [`input/触屏输入/01-触屏当鼠标-链路与手势.md`](input/触屏输入/01-触屏当鼠标-链路与手势.md) | 01 - 触屏当鼠标：链路与手势 |
| [`input/触屏输入/02-虚拟按键-布局与手势.md`](input/触屏输入/02-虚拟按键-布局与手势.md) | 02 - 虚拟按键：布局与手势 |
| [`input/触屏输入/03-排除区与native桥.md`](input/触屏输入/03-排除区与native桥.md) | 03 - 排除区与 native 桥 |
| [`input/触屏输入/04-设置与存储拆分.md`](input/触屏输入/04-设置与存储拆分.md) | 04 - 设置与存储拆分 |
| [`input/触屏输入/05-MC默认键位-26.3-SDL-vs-26.2-GLFW.md`](input/触屏输入/05-MC默认键位-26.3-SDL-vs-26.2-GLFW.md) | 05 - MC 默认键位：26.3 SDL vs 26.2 GLFW |
| [`input/触屏输入/06-两轮独立复核与修复复盘.md`](input/触屏输入/06-两轮独立复核与修复复盘.md) | 06 - 两轮独立复核与修复复盘 |
| [`input/输入-总览.md`](input/输入-总览.md) | 输入方案总览（鼠标 + 触屏：试过什么 / 在用什么 / 排除了什么） |
| [`input/输入延迟调查证据.md`](input/输入延迟调查证据.md) | 输入/帧率延迟调查全记录（2026-09-08，含收尾定案） |

## perf/ — 性能实验、平台能力调研、QoS/绑核、glthread 崩溃报告

| 文件 | 标题 |
|---|---|
| [`perf/QoS与绑核-实验报告.md`](perf/QoS与绑核-实验报告.md) | 性能优化：QoS 与绑核实验方案（2026-09-13） |
| [`perf/Vulkan后端-性能瓶颈清单与实验计划.md`](perf/Vulkan后端-性能瓶颈清单与实验计划.md) | Vulkan 后端性能：瓶颈清单与决定性实验计划（2026-09-19） |
| [`perf/glthread-GL-guard-方案.md`](perf/glthread-GL-guard-方案.md) | glthread B 方案：GL guard 转发层（2026-09-14） |
| [`perf/glthread崩溃-Bug报告.md`](perf/glthread崩溃-Bug报告.md) | Bug 报告：`GALLIUM_THREAD=1`（Mesa glthread）× Zink × 华为 Maleoon 驱动 → 访问未映射内存随机 SIGSEGV |
| [`perf/平台加速能力-调研.md`](perf/平台加速能力-调研.md) | 性能优化：平台加速能力与马良 GPU / 麒麟 X90 路径调研（2026-09-13） |
| [`perf/性能实验台与glthread-结论.md`](perf/性能实验台与glthread-结论.md) | 性能：实验台与基准（glthread 已应用侧修复） |

## adaptation/ — OHOS 适配件的取证、实验与历史版本记录

| 文件 | 标题 |
|---|---|
| [`adaptation/freetype-ohos.md`](adaptation/freetype-ohos.md) | FreeType 鸿蒙自编（libfreetype.so） |
| [`adaptation/jna-ohos.md`](adaptation/jna-ohos.md) | JNA native 随包（OHOS） |
| [`adaptation/ohaudio-backend.md`](adaptation/ohaudio-backend.md) | OpenAL OHAudio 后端（OpenSL ES → OHAudio 迁移） |
| [`adaptation/openal-ohos.md`](adaptation/openal-ohos.md) | OpenAL Soft 鸿蒙适配（自编 libopenal.so） |
| [`adaptation/oshi-cpu-info.md`](adaptation/oshi-cpu-info.md) | oshi CPU 信息鸿蒙适配（5.x–6.9.x oshi-core / 7.x FFM） |

## supply-chain/ — 供应链溯源、逐 so 名录与 BiSheng 试验的完整原篇

| 文件 | 标题 |
|---|---|
| [`supply-chain/bisheng-hnp-trial.md`](supply-chain/bisheng-hnp-trial.md) | BiSheng(毕昇) JDK hnp 嵌入试验记录（2026-09-08，结论：不可嵌入，已回滚） |
| [`supply-chain/per-so-catalog.md`](supply-chain/per-so-catalog.md) | el1 逐 so 名录（per-so catalog） |
| [`supply-chain/provenance-master.md`](supply-chain/provenance-master.md) | 技术资产溯源总表（Master Provenance） |
| [`supply-chain/supply-chain-retired/jna-analysis.md`](supply-chain/supply-chain-retired/jna-analysis.md) | JNA / libjnidispatch 调研（自编 vs 摘除） |
| [`supply-chain/supply-chain-retired/jna-selfbuild-recipe.md`](supply-chain/supply-chain-retired/jna-selfbuild-recipe.md) | JNA `libjnidispatch.so` 自编全栈留档（备不时之需） |
| [`supply-chain/supply-chain-retired/patchjna-agent.md`](supply-chain/supply-chain-retired/patchjna-agent.md) | patchjna_agent.jar 解剖 + 自研可行性 |

## project/ — 项目级早期路线/架构/清理/launcher/notes 重构历史

| 文件 | 标题 |
|---|---|
| [`project/launcher-rebuild.md`](project/launcher-rebuild.md) | launcher.jar 自编重建 — 实操指南（2026-09-10） |
| [`project/launcher净室-设计.md`](project/launcher净室-设计.md) | 净室 meow.launcher — 设计与实施 |
| [`project/notes重构-方案.md`](project/notes重构-方案.md) | notes 重构方案（临时方案档） |
| [`project/技术路线总纲-早期快照.md`](project/技术路线总纲-早期快照.md) | 技术路线总纲 |
| [`project/架构决策与踩坑-历史章节.md`](project/架构决策与踩坑-历史章节.md) | 架构决策与踩坑 —— 历史章节（Step0 / 独立窗口 / JRE 内嵌 / glthread 负项） |
| [`project/高频UI测试工具-实测与复盘.md`](project/高频UI测试工具-实测与复盘.md) | 高频 UI 测试工具实测与复盘（`gameview.py` 直连 hdc） |
| [`project/清理杂项-2026-09-07.md`](project/清理杂项-2026-09-07.md) | 清理杂项记录（2026-09-07 晚） |
| [`project/自研收编-总览与交接.md`](project/自研收编-总览与交接.md) | 收编自研路线与交接（2026-09-10，2026-09-11 更新） |

> 子目录（`launch/pojavexec-war/`、`render/渲染迁移评估/`、`input/触屏输入/`、`supply-chain/supply-chain-retired/`）保留为原专题分组，索引已列在上面。
