# GL 能力屏蔽：接口与操作规范

> 定位：**通用**（不限于 compute）。目标 = 让“某个 GL 能力在本进程 / 本设备上不可用”这件事可配置、可验证、可撤销。
> 实现面（为什么必须两层、代码落在哪）见 [`1.21.1崩溃-两条链与随包规避-方案.md`](1.21.1崩溃-两条链与随包规避-方案.md) §1；
> 旋钮清单见 [`运行时环境变量.md`](../../../00-current/运行时环境变量.md)；状态（是否默认开、哪些芯片命中）以 [`现状基线.md`](../../../00-current/现状基线.md) §5 第 23 条为准。

## 1. 四条硬规则

1. **先问“消费者从哪拿这个信息”，再选层** —— 屏蔽点必须落在它真正读的那份数据上。反例：过滤 `glGetStringi` ✗（LWJGL 不吃我们的 GL 包装）、只改扩展表 ✗（函数槽型探测如 `check_ARB_compute_shader` 不含 `ext.contains`）、`MESA_EXTENSION_OVERRIDE` 单独用 ✗（改不了 LWJGL 能力标志/版本组）。
2. **“能力”与“版本组”是两种东西，真值来源不同**：
   - **能力**（`GL_ARB_*` / `GL_EXT_*`）= “驱动公布 + 入口可解析”；
   - **版本组**（`OpenGL11..OpenGL46`）= 上下文自报的 **`GL_VERSION`**（`RendererInit.allowsVersionGroup` 读 `GL_VERSION`；LWJGL 自己只塞当前版本那一个名字，低版本组由版本号补）。
3. **至少落两个执行点，它们互补**：
   - ① **LWJGL 能力标志**（`MEOW_MASK_EXTENSIONS` → `RendererInit.isMasked`）⇒ 让经 LWJGL 读能力的模组走它自己设计好的降级路径；
   - ② **Mesa 扩展表**（`MESA_EXTENSION_OVERRIDE`，启动器从同一清单派生、只取 `GL_*`）⇒ 让绕过 LWJGL 的消费者也只得干净的 GL 错误，而非驱动崩溃。
4. **只做“真→假”**：伪造（假→真）需要驱动真能解析入口，不保证；不做。

## 2. 操作步骤

1. **选清单**：能力名写 `GL_ARB_x`；压版本组写 `OpenGLxy`（如 `OpenGL46`）。
2. **下发**（都是**数据**、免重编，任选）：
   - 临时/排障：在「**额外渲染环境变量**」写 `MEOW_MASK_EXTENSIONS=GL_ARB_x,OpenGL46`（启动器自动派生 `MESA_EXTENSION_OVERRIDE=-GL_ARB_x` ⇒ 两层都生效）。
     ⚠️ 它是**整体替换**而非追加：想“再补一个能力”必须把默认那条一起写上（默认 = `GL_ARB_compute_shader`），否则 compute 屏蔽两层同时消失。想关掉屏蔽写**显式空** `MEOW_MASK_EXTENSIONS=`（两层都不发）。
   - 长期默认：改 `GameLauncher.ets` 的 `defaultMask`（当前默认 = Kirin + 现代路径 ⇒ `GL_ARB_compute_shader`）。
   - 面向用户的开关：「编辑版本 → **屏蔽 GL_ARB_compute_shader**」（**逐实例**，**默认开 = 屏蔽**）。关掉 = 不屏蔽、两层都不下发 ⇒ 模组可用 compute，但本机驱动不稳可能直接崩，知情承担。它只影响 `defaultMask` 的取值：
     - 显式 `MEOW_MASK_EXTENSIONS` 整份覆盖默认清单（`capMask = maskOverride === null ? defaultMask : maskOverride`），此时开关不参与；
     - 落在 `versions/<id>/.hmmcraft/instance-settings.json` 的 `hmmcraftComputeShaderMasked`，仅显式 `false` 才写键；启动自证行打 `computeShader=on(default)/off(user)`。
   - ⚠️ **两种入口影响的层数不同**：env = 两层总闸；`-Dmeow.maskExtensions`（「额外 JVM 参数」）只驱动 ①（与 env 并集、只加不减；Mesa 层看不到 JVM 属性）⇒ 要两层都生效就写 env。

**实现位置**：`meowjrebridge.cpp` 的 setenv 顺序（桥内默认 → 启动器拼行 + 用户文本 → GL guard 失效安全）；启动器拼行在 `GameLauncher.ets` 的 `renderEnv`（顺序：`GALLIUM_THREAD` → `MEOW_GUARD_SYNC` → `MEOW_GL_QUADS=1`〔仅 1.15.x/1.16.x GLv4〕→ 屏蔽行 → 用户文本）。覆盖关系契约表见 [`运行时环境变量.md`](../../../00-current/运行时环境变量.md) §1.2。

3. **验证四判据**（缺一不可）：
   - **自证行**：`RendererInit: capability mask armed: […]` + 启动器 `capMask=on(…)`；
   - **行为判据**：该能力不被尝试（如 `Compiled culling/` ×0、`GL_INVALID_VALUE` 0）；
   - **反例判据**：别只看“没崩”，要看它走的是不是设计好的降级路径（如 `pipeline/instancing` ×26）；
   - **不失真**：`groups …` 与 `GL_VERSION` 自证行一致（4.2 就报 4.2），别让屏蔽连带把版本组压坏。
4. **记录**：SBOM（[`../../30-supply-chain/assets-digests.txt`](../../../30-supply-chain/assets-digests.txt)）写清单 + 产物摘要；notes 写机制与判据；代码里留自证行。
5. **可逆**：写 `MEOW_MASK_EXTENSIONS=` 关掉屏蔽；驱动修好后应撤销（按芯片门控是启发式）。

## 3. 禁止清单（实测或结构性反例）

| ✗ 别做 | 为什么 |
|---|---|
| 在 GL 层包装 `glGetStringi` / `GL_NUM_EXTENSIONS` | 到不了 LWJGL 的能力集（零影响） |
| 只改扩展表（Mesa 或自建包装） | 函数槽型探测（如 `check_ARB_compute_shader`）不含 `ext.contains`，够不着 |
| 去藏必需扩展（`SSBO` / `GL_ARB_shader_image_load_store` 等） | 会直接关掉依赖它的路径，比降级更糟 —— 只藏那一个出问题的能力 |
| 用版本号钝器（`MESA_GL_VERSION_OVERRIDE` / `MESA_EXTENSION_MAX_YEAR`） | 会连带藏掉一片必需扩展（本机 Mesa 无 `MESA_VK_*` 之类可夹版本） |
| 伪造能力（假→真） | 需要驱动真能解析入口，不保证；不做 |
| 把屏蔽当“修复” | 它把“驱动崩”换成“能力不可用”（性能代价）；真解在上游驱动，应并行上报 |

## 4. 边界

- 只覆盖**能力标志**，不动函数槽 ⇒ “忽略标志硬调该函数”的模组不会被拦住（由 Mesa 层兜成干净 GL 错误）。
- 只屏蔽经 LWJGL 的视图；模组若自带 JNI 直接查 GL，只有 Mesa 层兜底。
- 键名 = LWJGL 字段名（= 扩展名；版本组 = `OpenGLxy`）；换 LWJGL 世代要重生成 overlay（`gen_glcap.py` 带硬失败守卫：形状变了报错，不生成未经校验的文件）。
- 实机覆盖范围以 `现状基线.md` §5 第 23 条为准；本文件只记机制与规范，不承担状态声明。

## 相关

[`1.21.1崩溃-两条链与随包规避-方案.md`](1.21.1崩溃-两条链与随包规避-方案.md)（案例与判据）·
[`运行时环境变量.md`](../../../00-current/运行时环境变量.md)（`MEOW_MASK_EXTENSIONS` / 覆盖关系）·
[`原生崩溃排查-方法论与复盘.md`](../../../90-archive/research/原生崩溃排查-方法论与复盘.md)（通用排查套路）·
[`glthread-GL-guard-方案.md`](../../perf/glthread-GL-guard-方案.md)（另一条应用侧规避平台缺陷的先例）·
`tools/jre26/README.md`（JRE 构建与 digest）·
[`1.21.1-崩溃-两条链与随包规避.md`](../../../90-archive/analysis/render/1.21.1-崩溃-两条链与随包规避.md)（取证与原始物证索引）
