# GL4ES 在 26.2 的 glthread 启动期 SIGSEGV：根因与提案

> 已归档（2026-12-24；分析/历史记录，非当前事实。当前支持面见 [已知限制与待解.md §C19](../../../00-current/已知限制与待解.md)）。
> 日期：2026-12-24 ｜ 状态：用户实机确认「关 glthread 可玩」；根因已收敛到 Mesa glthread 与 GL4ES 路径缺少 guard；四条提案均未实施。
> 范围：MC **26.2 + GL4ES core**（`MEOW_GL3=1`）。不涉及 ≥26.3 的 SDL3 接入问题（见 C19 / §B11）。
> 性质：只读调研 + 用户实机反馈；**未改代码、未改支持面/自动档策略**。本文只记录研究结论与提案。

## 0. 结论

26.2 + GL4ES 的启动期 SIGSEGV **不是 GL4ES 的 GL 能力硬 block**，而是 GL4ES 路径**没有桌面 GL 路径的 GL guard 上传同步**，命中了 Mesa 25.0.1 glthread `tc_texture_subdata` 的已知竞态。

用户在本轮会话实机确认：**关闭「线程化渲染」（`GALLIUM_THREAD=0`）后，26.2 + GL4ES 可以正常游玩**。该次关闭 glthread 的运行没有对应的 `.logs` 日志留存在工作区；这是用户口头确认。

当前支持面策略未变：26.2 的自动档仍不导向 GL4ES，GL4ES 支持面仍按 1.17–26.1 记录；本次只把「为什么」和「可选的下一步」归档，供后续决定是否重开。

## 1. 证据

### 1.1 26.2 + GL4ES 的现有运行

工作区中实际是 26.2（或 26.2-Fabric）+ GL4ES core 的日志，均为 `glthread=on`：

- 主仓 `Harmomeow-Craft-Launcher/.logs/This PC-1798107795-hilog.txt`
  - `glthread=on guardSync=- renderer=gl4es`（第 531 行）、`extra render env: GALLIUM_THREAD=1`（第 537 行）
  - `created OpenGL ES 3.2 context for gl4es core backend (MEOW_GL3=1)`（第 1142 行）
  - `Using graphics backend OpenGL, using drivers: 3.3 Meowcraft (GLES 3.2 backend)`（第 1631 行）
  - `shader translator ready=1`（第 1646 行）
  - `Created: 2048x1024x0 minecraft:textures/atlas/armor_trims.png-atlas`（第 2024 行）
  - 随后 Render 线程致命 `SIG_DFL handler for signal: 11`（第 2037 行）
- 主仓 `Harmomeow-Craft-Launcher/.logs/This PC-1797350070-hilog.txt`（26.2-Fabric）：同样 `glthread=on`，在 `armor_trims` 图集创建后约 15ms 出现致命 `SIG_DFL handler for signal: 11`（第 1766、1779 行）。
- 主仓 `Harmomeow-Craft-Launcher/.logs/This PC-1797350706-hilog.txt`（26.2）：`glthread=on`。

### 1.2 对照

- 26.1 / 26.1.2 + GL4ES core 在 `glthread=on` 下可完整创建图集并进入世界（工作区 `This PC-1798107579-hilog.txt`、`This PC-1797349952-hilog.txt` 等）。
- 26.2 的 shader 翻译已经通过：r16 日志中 `[meowcore] translate ... ok=1` 连续出现，未见 `Couldn't compile` / `Failed to load required shader`。
- 早期 r7 的 26.2 失败是**另一件事**：28 条 pipeline 全部报 `error: buffer block with binding \`1' has mismatching definitions`（主仓 `.logs/This PC-1790089454-hilog.txt` 第 919 行起）。这是跨 stage UBO 定义/绑定的翻译问题，r8 `uniform block cross-stage` 之后已不出现。

### 1.3 失败形态

失败点不是 GL 版本/扩展门槛，也不是 shader 编译失败，而是**图集贴图上传阶段**的进程原生崩溃：

- GL4ES 路径已经接受 MC 26.2 的 GL 3.3 能力与 shader 管线；
- 崩溃前最后一批 MC 日志是图集创建；
- 该形态与桌面 GL 26.x 在 GL guard 之前的 glthread 崩溃一致。

## 2. 机制

### 2.1 根因：Mesa glthread 的 staging 分支

- 系统 Mesa 25.0.1 的 `tc_texture_subdata` 在 `parse_renderpass_info && tc->in_renderpass` 时走 renderpass staging 分支；该分支直接调用前端线程的 `pipe->buffer_subdata`，并存在 `layer_stride * depth` 的越界读问题。
- 上游修复：`5983a554616d`（`util/tc: fix buffer over-read and thread race in staging texture_subdata`）。
- `glFlush` 有效的原因：`tc_flush` 置 `tc->in_renderpass=false` 并排空 batch，使后续上传走安全的 `_tc_sync + pipe->texture_subdata` 路径。
- 详细取证与崩溃链见 [`../perf/glthread崩溃-Bug报告.md`](../perf/glthread崩溃-Bug报告.md)。

### 2.2 为什么只有 GL4ES 路径中招

GL guard（`libmeowglguard.so`）**只挂在桌面 GL 路径（`openglv4`）**：

- 启动器用 `-Dorg.lwjgl.opengl.libname=libmeowglguard.so` 让 LWJGL 从 guard 解析 GL；guard 内部 `dlopen("libGLv4.so")`。
- 它对 8 个贴图上传入口返回 wrapper，按 `MEOW_GUARD_SYNC` 在上传后 `glFlush` / `glFinish`；其余 GL 调用透传。
- 它还在 1.15/1.16 的 legacy GLv4 compat 路径承担 `GL_QUADS` 兼容与 smart preflush。
- GL4ES 路径不加载 guard；`MEOW_GUARD_SYNC` 在 GL4ES 路径没有消费者。启动器仍会为 GL4ES 置 `GALLIUM_THREAD=1`，因此 GL4ES 路径在 26.2 下处于「glthread 开、上传同步没有」的状态。

设计/边界见 [`../../../20-design/perf/glthread-GL-guard-方案.md`](../../../20-design/perf/glthread-GL-guard-方案.md)（§3 明确写了「GL4ES 路径无 guard」）。

### 2.3 GL guard 当前是什么

- 位置：主仓 `Harmomeow-Craft-Launcher/libs/meowcraftlib/src/main/cpp/meowcraftbridge/meowglguard.c`。
- 作用：桌面 GL 的 GL 函数解析代理 + 贴图上传同步 + legacy `GL_QUADS` 兼容。
- 同步策略（按版本）：26.x 默认每次上传后 `glFlush`；1.15.x 为 smart preflush；1.16.x 与 1.17–1.21.x 为 `none`；`finish` 可选（更稳但更卡）。
- 它是**补偿**，不是 root fix；root fix 仍是把系统 Mesa 带到含 `5983a554616d` 的版本。

## 3. 可行提案（均未实施）

### P0（零代码，优先验证）：`ZINK_DEBUG=norp`

静态推理链：

1. `norp` 会把 `screen->driver_workarounds.track_renderpasses` 设为 `false`（工作区 `stuffs/research/mc/mc-invest/mesa-src/mesa-25.0.1/src/gallium/drivers/zink/zink_screen.c:3021`）。
2. Zink 创建 threaded context 时令 `parse_renderpass_info = screen->driver_workarounds.track_renderpasses`（工作区 `stuffs/research/1.14-glv4-animal-textures/lead-zink/src/gallium/drivers/zink/zink_context.c:5610`）。
3. 问题分支条件包含 `tc->options.parse_renderpass_info && tc->in_renderpass`（工作区 `stuffs/research/mc/mc-invest/mesa-src/mesa-25.0.1/src/gallium/auxiliary/util/u_threaded_context.c:3155`）。

因此 `ZINK_DEBUG=norp` **静态上可使该分支不可达**，同时保留 `GALLIUM_THREAD=1`。

验证方式（用户可零代码执行）：26.2 实例保持「线程化渲染」开启，在「额外渲染环境变量」写 `ZINK_DEBUG=norp`，选 GL4ES，启动后检查是否进入世界、日志是否仍出现致命 signal，并记录 FPS / 长跑情况。

代价/注意事项：

- 关闭 Zink 的 renderpass tracking/optimization，FPS 影响未测；
- 是进程级 Mesa 开关，不是只针对上传的局部同步；
- 不可与 `ZINK_DEBUG=rp` 同时使用；
- 尚未实机验证，不建议直接作为默认注入。

### P1（较小的代码改动）：给 GL4ES core 补上传同步

现状：`meowcore.c` 只包装了 `glTexImage2D`；`glTexSubImage2D`、`glTexImage3D`、`glCompressedTexImage2D` 等上传入口是直接从 `libGLESv3.so` 解析的，没有同步。

提案：

1. 在 `tools/gl4es/deltas/glcore/src/gl/meowcore/meowcore.c` 给贴图上传家族加 wrapper：
   - 最小可先覆盖 26.2 实际使用的 `glTexImage2D` + `glTexSubImage2D`；
   - 稳妥则补齐 3D / compressed 等族成员。
2. wrapper 调用真实 GLES 后，按 `MEOW_GUARD_SYNC` 执行 `glFlush` / `glFinish`；`GALLIUM_THREAD=0` 或 `MEOW_GUARD_SYNC=none` 时纯透传。
3. 启动器仅对 `gl4es + 26.2` 注入 `MEOW_GUARD_SYNC=flush`，`GALLIUM_THREAD=1` 保持不变；用户额外环境变量仍可覆盖。
4. 不改 1.17–26.1 的默认同步策略，避免 1.21.10 约 2800 次/秒的小图上传被每次 `glFlush` 拖垮。

这是把桌面 GL 的 guard 机制搬到 GLES 层；代价是 26.2 每次上传多一次 flush。若 `flush` 仍不稳定，可用 `MEOW_GUARD_SYNC=finish` 验证。

### P1b（可选优化）：smart preflush

若 P1 的每次上传 flush 性能不可接受，可再引入 draw-dirty 追踪：仅在 draw 后第一次上传前 flush 一次，连续上传不重复。此方案代码面更大，且需要覆盖 26.2 的 draw 入口（`glDrawArrays*`、`glDrawElements*`、`*Instanced*`、`*Indirect` 等），漏追加入口会退化为不保护；建议放在 P1 之后。

### P2（当前保底）：仅对 `gl4es + 26.2` 强制关 glthread

用户已实测有效：`GALLIUM_THREAD=0`。改动最小、完全绕开 Mesa glthread，但丢失 glthread 的性能收益。可作为基线，和 P0/P1 做 A/B。

### P3（根本修复）：更新系统 Mesa

让系统 `libgallium` 包含 `5983a554616d` 后，桌面 GL 与 GL4ES 都不再需要应用侧上传同步。系统库不由 App 控制，需系统/厂商更新；自行随包 patched `libgallium` 成本高、ABI 耦合重，优先级应低于 P0/P1。

## 4. 建议的验证顺序

1. 先做 P0 的零代码实机 A/B（`ZINK_DEBUG=norp`，glthread 保持开启）。
2. 若有效：评估 FPS 与长跑，再决定是否仅对 `gl4es + 26.2` 自动注入；同时可顺手对比 26.2 桌面 GL（`norp` + `MEOW_GUARD_SYNC=none` vs 现有 guard 的每次 flush）。
3. 若无效或性能不可接受：做 P1（先 `glTexImage2D` + `glTexSubImage2D`，`flush`）。
4. 若 P1 太卡：再考虑 P1b smart preflush。
5. 长期推动系统 Mesa 更新；在此之前 P2 作为已知可用的保底方案。

## 5. 未做 / 待验证

- `ZINK_DEBUG=norp` 未实机验证；性能/长跑未知。
- `meowcore` 上传 wrapper 未实现。
- 关闭 glthread 的 26.2 运行无对应 `.logs` 留存（用户口头确认）。
- 本次未改现有支持面与自动档策略；当前策略仍见 C19 / §B11。
- 26.3+ 的 SDL3 接不上 gl4es 是独立问题，见 §B11。

## 6. 相关

- [`../perf/glthread崩溃-Bug报告.md`](../perf/glthread崩溃-Bug报告.md)
- [`../../../20-design/perf/glthread-GL-guard-方案.md`](../../../20-design/perf/glthread-GL-guard-方案.md)
- [`../../../20-design/render/gl4es/GL33到GLES32后端-方案.md`](../../../20-design/render/gl4es/GL33到GLES32后端-方案.md)
- [`MC26.x渲染栈-差异分析.md`](MC26.x渲染栈-差异分析.md)
- [`../../../00-current/已知限制与待解.md`](../../../00-current/已知限制与待解.md) §C19 / §B11
