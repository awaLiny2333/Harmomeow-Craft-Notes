# OpenAL Soft 鸿蒙自编（libopenal.so）

> 当前适配事实；历史 / 取证过程见 [archive: openal-ohos.md](../90-archive/analysis/adaptation/openal-ohos.md)。
> 相关：溯源 [`provenance-master.md`](../30-supply-chain/provenance-master.md)、逐 so [`per-so-catalog.md`](../30-supply-chain/per-so-catalog.md) §B；
> 后端行为见 [`ohaudio-backend.md`](ohaudio-backend.md)；构建入口 `Harmomeow-Craft-Launcher/tools/openal/README.md`。

## 0. 一句话

随包 `libopenal.so` = **OpenAL Soft 1.24.3 + OHOS 移植 + 自研 OHAudio 后端（默认）+ `ALC_SOFT_system_events` 导出**。源码级自编，随 `meowlwjgls` 并入两套 JRE HSP 的 el1，服务 MC 全部音频。

## 1. 当前行为与适用范围

- 版本：OpenAL Soft **1.24.3**（上游 `ref/openal-soft`，含 1.21–1.25 tag）。
- 默认后端 **OHAudio**（`BackendList` 中 `ohaudio` 排在 `opensl` 之前）；OpenSL 后端保留作回退，可用 `ALSOFT_DRIVERS=opensl` 强制。
- 一份 `.so` 服务全部受支持 MC 版本（1.6.x–26.4.x），无按版本分支。
- 音频验收：MC 1.21.10 与 26.1.2 音频 / BGM 正常；26.x 的 `CallbackDeviceTracker` 依赖 `ALC_SOFT_system_events`，已导出。
- 用户 `.minecraft` 零改动。

## 2. 适配内容（当前有效的三处）

补丁与构建脚本在 `Harmomeow-Craft-Launcher/tools/openal/`，由 `rebuild_for_meowcraft.sh` 自动依次应用：

1. **OpenSL 后端移植**（`patch_openal_ohos.py`）：上游 `alc/backends/opensl.cpp` 为 Android 编写（`SLES/OpenSLES_Android.h`、Android simple buffer queue IID、`jni.h`）；OHOS 只有 `SLES/OpenSLES_OpenHarmony.h` + `SL_IID_OH_BUFFERQUEUE` + `SLOHBufferQueueItf`。补丁把后端改为 OHOS OpenSL ES：
   - 中性别名 `MeowBufferQueueItf` / `MeowBufferQueueState` / `MeowDataLocator_BufferQueue`，OHOS 映射到 OH buffer queue；
   - OHOS 回调多一个 `size` 参数；创建 player / recorder 时不请求可选接口，随后 `GetInterface` 取缓冲队列；
   - 编译掉 Android 专有的 stream type / recording preset 配置块；`jni.h` 仅在非 OHOS 引入。
   - **dynload 修正**：原补丁让 `SLES_SYMBOLS(LOAD_SYMBOL)` 用 `#f` 加载宏名 `MEOW_SL_IID_BUFFERQUEUE`（不会展开 ⇒ 找不到符号；OHOS 实际导出 `SL_IID_OH_BUFFERQUEUE`）。现改为独立别名 `MEOW_SL_IID_BUFFERQUEUE_LOAD` + 二级字符串化，`strings` 中加载名已是 `SL_IID_OH_BUFFERQUEUE`；`ALSOFT_DRIVERS=opensl` 回退路径符号已修复（待专项实机验收）。
2. **OHAudio 后端**（`patch_openal_ohaudio.py` + `tools/openal/ohaudio/{ohaudio.cpp,ohaudio.h}`）：新增 `alc/backends/ohaudio.cpp` 并注册为默认；详见 [`ohaudio-backend.md`](ohaudio-backend.md)。
3. **导出补全**（`patch_openal_events_export.py`）：1.24.x 的导出受 `-Wl,--version-script=libopenal.version`（`local: *`）与 `ALC_API` 双重控制；上游 `alcEventIsSupportedSOFT` / `alcEventControlSOFT` / `alcEventCallbackSOFT` 两处都缺 ⇒ 默认被裁。补丁补 `ALC_API` 并列进 `libopenal.version`，保证 MC（LWJGL dlsym）可见。

## 3. 数据流

```
JVM org.lwjgl.openal → System.loadLibrary("openal")
  → el1 <meowjre|meowjrelegacy>/libs/arm64/libopenal.so（自编）
  → 默认 OHAudio 后端（OH_AudioStreamBuilder → OnWriteData 直渲）
  → 系统音频；`ALSOFT_DRIVERS=opensl` 时走 OHOS OpenSL ES 后端
```

## 4. 分发与部署

- 源件：`Harmomeow-Craft-Launcher/libs/meowlwjgls/libs/arm64-v8a/libopenal.so`；`natives.manifest` 记 `common` 项，sha256 `a404ed86…`。
- `meowlwjgls` 是 HAR：编译期把 13 个组件 native **并入 `meowjre` 与 `meowjrelegacy` 两个 HSP**；换件后须重做两个 HSP 与 entry HAP：`devecocli build --modules entry meowjre meowjrelegacy`，再按部署规范安装。
- 装包后 HSP 内件会被 hvigor 再次 `--strip-all`，其哈希与源件不同属预期；用同款 strip 复现比对或 `tools/lwjgl/install_natives.sh --verify` 核对。

## 5. 构建与验证入口

```sh
# 本项目：从 ref/openal-soft 拉 tag worktree → 三补丁 → 构建 → 落 meowlwjgls
sh Harmomeow-Craft-Launcher/tools/openal/rebuild_for_meowcraft.sh 1.24.3   # 默认 tag 1.24.3
# 通用脚本（路径全参数化，可独立复用）
sh Harmomeow-Craft-Launcher/tools/openal/build_openal_meow.sh --src <源码树> --sdk-native <SDK>/native --out <目录>
```

- 当前产物：`a404ed8690afa7872404ced0c6b83a8df605e6f402e8e223176bdd20d8866ccf`（strip 后，1,201,920 B；33 个 `alc*` + 179 个 `al*` 导出，含三个 `alcEvent*SOFT`）；`DT_NEEDED` = `libohaudio.so` / `libhilog_ndk.z.so` / `libc++_shared.so` / `libc.so`（`libOpenSLES.so` 由 OpenSL 后端运行时加载，不在 NEEDED）。与 [`assets-digests.txt`](../30-supply-chain/assets-digests.txt) 一致。
- 构建开关：`ALSOFT_BACKEND_OPENSL=ON`、`ALSOFT_BACKEND_OHAUDIO=ON`，其余后端全关；`-DHAVE_GCC_PROTECTED_VISIBILITY=0 -DHAVE_GCC_DEFAULT_VISIBILITY=1`（OHOS 交叉编译下 CMake visibility 探测会误判 ⇒ 否则零导出）；`-DALSOFT_UPDATE_BUILD_VERSION=OFF`（worktree 的 git 版本见证步骤在 `.git` 文件形态下报错）。
- 同 tag + 同 SDK / 工具链 + 同构建路径下逐字节可复现（构建脚本内置导出断言）。

## 6. 当前限制与残留

- **`ALC_SOFT_reopen_device`**：上游 `alext.h` 的 `alcReopenDeviceSOFT` 未加 `ALC_API` ⇒ 不导出，LWJGL dlsym 告警（与 OHAudio 无关，OpenSL 版同样存在）；要消除需给该符号加导出。
- `getClockLatency` 用基类估计；可用 `GetAudioTimestampInfo` 提升 A/V 同步精度（未做）。
- 上游 `opensl.cpp` 格式串在 OHOS 下 `SLresult` 为 64 位、`-Wformat` 告警；仅错误路径日志，不阻断。
- 诊断探针：`ohaudio.cpp` 保留一条一次性 hilog probe（tag `MeowOHAudio`）；桥固定 `ALSOFT_LOGLEVEL=0` 关闭 OpenAL 自身日志。
- 其余延迟与 FAST 相关限制见 [`ohaudio-backend.md`](ohaudio-backend.md) §9。
- **OpenSL 回退**：dynload IID 符号已修，尚未做 `ALSOFT_DRIVERS=opensl` 的专项实机验收。
- **OpenAL 1.25.2 暂不升级**：当前 Clang 15 / libc++15 编不动其 C++20 源码。

## 相关

- 后端：[`ohaudio-backend.md`](ohaudio-backend.md)
- 溯源：[`provenance-master.md`](../30-supply-chain/provenance-master.md)、[`per-so-catalog.md`](../30-supply-chain/per-so-catalog.md)
- 工具：`Harmomeow-Craft-Launcher/tools/openal/README.md`
