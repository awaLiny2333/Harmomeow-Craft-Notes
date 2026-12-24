# OpenAL OHAudio 后端（默认）

> 当前适配事实；历史 / 取证过程见 [archive: ohaudio-backend.md](../90-archive/analysis/adaptation/ohaudio-backend.md)。
> 相关：[`openal-ohos.md`](openal-ohos.md)（自编 `libopenal.so` 与 OpenSL 移植）、溯源 [`provenance-master.md`](../30-supply-chain/provenance-master.md)；工具 `Harmomeow-Craft-Launcher/tools/openal/README.md`。

## 0. 一句话

自编 `libopenal.so` 内新增 `alc/backends/ohaudio.cpp`，注册为**默认后端**；OpenSL 后端保留作回退。OHAudio（`OH_Audio`）是 OHOS 推荐音频 API，OpenSL ES 已被官方标记「不再推荐」。

## 1. 当前行为与配置

| 项 | 当前选择 |
|---|---|
| 后端顺序 | `BackendList` 中 `ohaudio` 在 `opensl` **之前** ⇒ 默认 OHAudio；初始化按顺序尝试，选定后无运行时自动切换 |
| 强制 / 回退 | `ALSOFT_DRIVERS=opensl` 强制 OpenSL；`ALSOFT_DRIVERS=ohaudio` 强制 OHAudio |
| 播放模型 | 直渲：`OH_AudioRenderer_OnWriteDataCallback` 回调里 `mDevice->renderSamples()`（无额外线程 / ring / 拷贝） |
| 捕获模型 | `OnReadData` 推入 ring buffer，`captureSamples` 从 ring 读 |
| 流配置 | `USAGE_GAME` + `ENCODING_TYPE_RAW` + 请求 `LATENCY_MODE_FAST` + 10ms 帧；FAST 不可用系统自动降级 NORMAL |
| 格式 | U8 / S16LE / S32LE / F32LE；生成后回查采样格式 / 声道 / 采样率（OHAudio 不做格式转换） |
| 错误处理 | 错误回调 → `mDevice->handleDisconnect` |
| 日志 | 桥固定 `ALSOFT_LOGLEVEL=0` 关闭 OpenAL 自身日志；`ohaudio.cpp` 保留一条一次性 hilog 探针（tag `MeowOHAudio`，打印采样率 / 格式 / 回调帧 / FAST / 延迟） |

## 2. 实现落点与启用判据

| 项 | 位置 / 取值 |
|---|---|
| 后端源码 | 主仓 `tools/openal/ohaudio/{ohaudio.cpp,ohaudio.h}`（按 OpenAL 1.24 API：`open(std::string_view)`、`enumerate`、fmt、`DeviceBase` 的 `m*` 成员） |
| 安装器 | `tools/openal/patch_openal_ohaudio.py`（拷入源码 + 改 CMake / config / `alc.cpp`；1.24.x 用 `config_backends.h.in`） |
| 构建开关 | `-DALSOFT_BACKEND_OHAUDIO=ON` + `-DALSOFT_BACKEND_OPENSL=ON`（其余后端全关） |
| 启用判据 | 产物 `config_backends.h` 有 `HAVE_OHAUDIO`；`BackendList` 顺序 OHAudio → OpenSL；链接 `libohaudio.so`（构建脚本断言）；`DT_NEEDED` 含 `libohaudio.so` |
| 平台依赖 | OHOS OHAudio C API：所需接口均 ≤ API 23（`SetRendererWriteDataCallback`@12、`GetAudioTimestampInfo`@15、`GetLatency`@23）；项目 API 23，设备 API 26；设备 `/system/lib64/ndk/libohaudio.so` 存在 |

## 3. 数据流

```
JVM org.lwjgl.openal → System.loadLibrary("openal")
  → el1 <HSP>/libs/arm64/libopenal.so
  → OpenAL 选中 ohaudio 后端（BackendList 首个可用）
  → OH_AudioStreamBuilder_Create(RENDERER) → Set* → GenerateRenderer
  → OH_AudioRenderer_Start → 系统回调 OnWriteData(buffer, len)
      → mDevice->renderSamples(buffer, len/frameSize, channels)
```

## 4. 分发与回退

- 与 [`openal-ohos.md`](openal-ohos.md) 是同一份 `libopenal.so`：`libs/meowlwjgls/libs/arm64-v8a/libopenal.so`，编译期并入 `meowjre` 与 `meowjrelegacy` 两个 HSP；改件后重做两个 HSP 与 entry HAP。
- 回退：`ALSOFT_DRIVERS=opensl` 强制 OpenSL 后端；OpenSL 后端运行时加载 `libOpenSLES.so`（不在 `DT_NEEDED`）。OpenAL 初始化时按 `BackendList` 顺序尝试下一个后端。

## 5. 验证入口

```sh
sh Harmomeow-Craft-Launcher/tools/openal/rebuild_for_meowcraft.sh 1.24.3   # 自动做 OpenSL 移植 + OHAudio 后端 + 事件导出 + 构建
```

- 产物：`a404ed8690afa7872404ced0c6b83a8df605e6f402e8e223176bdd20d8866ccf`（1,201,920 B）；`DT_NEEDED` 含 `libohaudio.so`；导出 33 `alc*` + 179 `al*`（含 `ALC_SOFT_system_events`）。
- 后端在跑的证据：`config_backends.h` 的 `HAVE_OHAUDIO` + `BackendList` 顺序 + `libohaudio.so` 链接；运行期看 hilog `MeowOHAudio` 探针与默认音频正常。

## 6. 版本与导出约束

- 基线版本 **OpenAL Soft 1.24.3**；1.24.x 的导出受 `-Wl,--version-script=libopenal.version`（`local: *`）与 `ALC_API` 双重控制，`alcEventIsSupportedSOFT` / `alcEventControlSOFT` / `alcEventCallbackSOFT` 上游两处都缺 → 由 `patch_openal_events_export.py` 补 `ALC_API` 并列名。
- 升级 OpenAL 或改动补丁后：`rebuild_for_meowcraft.sh [tag]` 指定 tag 重建，并复查导出面 / `HAVE_OHAUDIO` / 实机音频。

## 7. 构建入口

`tools/openal/build_openal_meow.sh`（通用，路径全参数化）与 `tools/openal/rebuild_for_meowcraft.sh`（本项目 wrapper）见 [`openal-ohos.md`](openal-ohos.md) §5。

## 8. 运行约束（改动后端必读）

- **拉取式回调**：`OnWriteData` 必须填满 `audioDataSize` 字节；填不满要给静音或返回 INVALID。
- **实时约束**：回调线程内禁阻塞 / 加锁 / 日志 / 控制 API；`handleDisconnect` 只能在错误回调里调。
- **单位混用**：回调长度 = 字节、`GetFrameSizeInCallback` = 帧、`GetTimestamp` = 帧+ns、`GetLatency` = ms；`renderSamples` 的 `frameStep` = 声道数。
- **FAST 是尽力而为**：需 48kHz + 支持设备 + 帧 5/10/15/20ms，否则静默降级 NORMAL。

## 9. 延迟与当前限制

- **当前实测**：`fast=1`（已开），48kHz / S16LE / 10ms 回调 / 20ms OpenAL 缓冲；`GetLatency()` 系统路由延迟 ≈ **25ms**（HAL / 硬件路径，应用层无杠杆）。
- **回调与缓冲保持 10ms / 20ms**：更小回调（5ms）不改变 ~25ms 路由延迟，且余量更小。
- `getClockLatency` 当前用基类估计；可改用 `GetAudioTimestampInfo` 提升 A/V 同步精度（未做）。
- `ALC_SOFT_reopen_device` 告警（`alcReopenDeviceSOFT` 未加 `ALC_API` 而未被导出；与 OHAudio 无关）见 [`openal-ohos.md`](openal-ohos.md) §6。
- 运行期无 OHAudio → OpenSL 的自动切换；需要回退时用 `ALSOFT_DRIVERS=opensl`。

## 相关

- OpenSL 移植与导出：[`openal-ohos.md`](openal-ohos.md)
- 工具：`Harmomeow-Craft-Launcher/tools/openal/README.md`
- 官方文档：OHAudio 播放 `…/using-ohaudio-for-playback`、低时延 `audio-fast-playback`、切换指南 `replace-opensles-by-ohaudio`
