# gl4es FPE：`GL_TEXTURE_MAX_LEVEL` 与 mipmap 完整性修复（2026-12-24）

> 已归档（2026-12-24；分析/历史记录，非当前事实。当前事实见 [gl4es纹理mipmap-MAX_LEVEL修复](../../../20-design/render/gl4es/纹理mipmap-MAX_LEVEL-修复.md)。）

> 机制 / 原理档；当前随包件与验证状态见 [`../../00-current/现状基线.md`](../../../00-current/现状基线.md) §5 第 36 条，
> 已知边界见 [`../../00-current/已知限制与待解.md`](../../../00-current/已知限制与待解.md) §C23；
> 操作/历史记录见主仓 `tools/gl4es/README.md`；评审与修复记录见工作区根 `stuffs/prs/pr-10/{review.md,fix.md}`。

## 1. 问题与根因

- MC 1.16.5 / 1.7.10 的方块图集用 `glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAX_LEVEL, mipmapLevels)`
  限制 mip 链（默认 4；`mipmapLevels=0` 时设为 0），并只上传 `0..max_level` 级；同时
  `MIPMAP_BLOCK_SHEET` 保持 `GL_TEXTURE_MIN_FILTER=GL_NEAREST_MIPMAP_LINEAR`。桌面 GL 依靠
  `GL_TEXTURE_MAX_LEVEL=0` 把 LOD 钳在 level 0。
- 上游 gl4es（`v1.1.6-91-g81547d98`）在 `texture_params.c` 记录 `texture->max_level` 后丢弃
  （`return; // not on GLES`），即使底层 GLES 已是 ES 3.x 或支持 `GL_APPLE_texture_max_level`。
- 上游 `texture.c` 会在 `level == max_level` 后继续用 CPU `pixel_halfscale` 合成 `>max_level` 级，
  且 `max_level==0` 抑制条件写成 `max_level==base_level && max_level==0`（MC 未显式设`BASE_LEVEL`，
  默认 `-1`，条件不成立）；`realize_textures(1)` 还可能对整个图集调用 `glGenerateMipmap`，覆盖
  MC 自算的 alpha-aware mipmap。结果是远处雪地/石头偏棕、偏粉或模糊。
- 首版 PR #10 的缺口：`level >= max_level` 时置 `mipmap_done=1` 只判开关，没判
  “该 target 的 `GL_TEXTURE_MAX_LEVEL` 是否真正可转发”。纯 ES2 / 无扩展驱动（`has_max_level=0`）
  时，`level==max_level` 的 1×1 子矩形不会补齐 `>max_level` 级，`realize_textures(1)` 又因
  `mipmap_done=1` 跳过 `glGenerateMipmap` ⇒ 更高级只剩 `NULL` 分配（未定义/黑）。

## 2. 设计：能力/目标单一决策

- **纯决策 helper** `deltas/glcore/src/gl/meowtexmax.h`（header-only，host 可测）：
  - `meow_tex_max_level_supported(esversion, ver, exts)`：
    `esversion>=3`，或 `GL_VERSION` 含 `"OpenGL ES 3."`，或 `GL_EXTENSIONS` 中存在**精确 token**
    `GL_APPLE_texture_max_level`（避免子串误判）；
  - `meow_tex_max_level_target_for(target)`：1D/2D/3D/RECT → `GL_TEXTURE_2D`，cube/cube-face →
    `GL_TEXTURE_CUBE_MAP`，proxy/未知 → 0（不可转发）；
  - `meow_tex_mark_mipmap_done` / `meow_tex_reset_mipmap_done` / `meow_tex_suppress_zero_max`：
    把“能否钳制 / 是否 `mipmap_done` / `max_level==0` 抑制 / level-0 复位”收口为纯函数。
- **转发点**：`gl4es_glTexParameterfv(GL_TEXTURE_MAX_LEVEL)` 仅在可转发时经 `realize_bound` 转发
  `gles_glTexParameteri(target, GL_TEXTURE_MAX_LEVEL, param)`（cube/face 显式绑定 cube 对象）并刷新
  `bound_changed`；`samplerParameterfv` 命中分支同样刷新。`meow_gles_has_tex_max_level()` 进程内
  原子缓存一次探测，打印 `[meow-gl4es] tex-max-level=<0|1> (...)` 自证行。
- **所有 mip 合成/上传调用方统一接入**：`texture.c`（`glTexImage2D`/`glTexSubImage2D`/
  `glTexStorage2D`）、`texture_read.c`（`glCopyTexSubImage2D` 的独立 mipmap 路径）、
  `texture_compressed.c`（DXT 模拟的 `level>0` 手写合成）。可转发时按 `max_level` 截断合成链并
  标记 `mipmap_done`；不可转发时保留上游合成 + `realize_textures` 的 `glGenerateMipmap` 回退。
- **`max_level==0`**：`base_level<=0 && max_level==0` 时把 `*_MIPMAP_*` 折叠为 `NEAREST`/`LINEAR`
  并置 `mipmap_need=0`；`level==0` 重分配时按 helper 复位 `mipmap_done`；`glTexStorage2D` 截取
  `levels-1` 为 `max_level` 时同步转发。
- **`realize_textures(1)`**：调用 `gles_glGenerateMipmap(target)` 前同步 `gleshard->active`，
  且仅在“可转发 / 上游 fallback”语义一致时决定是否跳过。
- **A/B 逃逸**：`MEOW_TEX_MAX_LEVEL=0` 整组关闭（探测、转发、min-filter 折叠、`mipmap_done` 新门控、
  copytex/compressed/storage 新路径、realize active/target 修复等均回到上游）；保留一行 stderr 提示，
  进程内缓存、需重启。既有 depth24 / QUADS / fog / ctx 修复不随该开关回退。

## 3. 语义不变量

1. **不猜能力**：只有 `target != 0`（`has_max_level` 且 target 可归一）才允许做 MAX_LEVEL 钳制；
   否则必须走上游全链合成 / `glGenerateMipmap`，`>max_level` 不得留未定义级。
2. **`mipmap_done` 只表示“显式链已完整”**：仅在可转发、`level>=max_level` 或到达
   `maxlevel(w,h)` 时置位；纯 ES2 fallback 不得因新逻辑提前置位。
3. **不按 MC 版本分支**：所有判定基于 GL 能力/目标/调用参数；1.16.5 与 1.7.10 共用同一路径。
4. **`MEOW_TEX_MAX_LEVEL=0` = 上游语义**（除一行日志与进程级缓存）；用于 A/B 与回退。

## 4. 验证与边界

- host 单测：`tools/gl4es/tests/test_max_level.c`（纯决策/能力/目标/回退分支）；主仓
  `tools/gl4es/README.md` 记录 Linux OHOS SDK 重建、ELF/清单/`install_natives.sh --verify` 与产物哈希。
- FPE 桥请求 ES2 上下文（`EGL_CONTEXT_CLIENT_VERSION=2` / `LIBGL_ES=2`），但本机 Mesa 在该上下文报
  `GL_VERSION=OpenGL ES 3.2`；故能力判定必须同时信任 `GL_VERSION`，不能只看 `hardext.esversion`。
- 纯 ES2 且无扩展的驱动无法转发 MAX_LEVEL：保留上游 fallback，原 MAX_LEVEL 跨 sprite 混色不保证消除
  （见 `已知限制与待解.md` §C23）；该路径由 host 单测覆盖，设备侧待验证。
- 设备验证项与 r2 状态见 `现状基线.md` §5 第 36 条。
