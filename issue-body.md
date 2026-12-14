### 问题描述

AndVM 0.0.11 BETA(14) 在小米 Redmi（Xiaomi 25053RT47C，Android 15 / SDK 35）上导入 realme RMX6688 官方 Android 15 OTA 固件后，虚拟机**冷启动超过 10 分钟未完成**，用户停止并导出日志。

`umk-report.json`：`status=STOPPED`，`bootReady=false`，`startupExited=false`，`exitCode=143`（SIGTERM），`durationMillis=664947`（约 11 分钟），`desktopBootstrapWatchdogSeconds=600`（10 分钟看门狗触发）。`blockers` 列三项：`COLD_START_BUDGET_NOT_MET`、`ANDROID_USERSPACE_PREREQUISITES_FAILED`、`ANDROID_BINDER_RESULT_MISSING`。`zygoteEntryDurationMillis=18561`（超预算），`systemServerEntryDurationMillis=20731`（预算内）。大量框架服务状态为 `MISSING_RESULT`（`gsiFrameworkServiceState`、`gsiApexServiceState`、`gsiHwServiceManagerState`、`gsiSystemSuspendState`、`gsiInstalldState`、`gsiCoreServicesState`、`gsiGate10State`、`gsiPackageManagerState`、`gsiGate13State`），`gsiZygoteState`、`gsiSystemServerState`、`gsiDataState` 为 `VALIDATED`。

### 环境信息

- **App 版本**：AndVM 0.0.11 BETA(14)，CN 渠道，包名 `com.lerist.andvm`，应用 ID `10C3710B29DB432E3026A3E0D115D786`
- **宿主设备**：Xiaomi 25053RT47C（Redmi），Android SDK 35
- **客户机 ROM**：realme RMX6688 官方 OTA `811_sign_RMX6688_11_A_OTA_0380_all_Qt92xR_10010111.zip`，Android 15 / SDK 35
  - 构建指纹：`realme/RMX6688/RE602AL1:15/AP3A.240617.008/V.346718d-14f8677-14f8675:user/release-keys`（my_manifest/odm）；`oplus/ossi/ossi:15/AP3A.240617.008/1757326725178:user/release-keys`（product/system/system_ext）；`oplus/ossi/ossi:15/AP3A.240617.008/1756131725502:user/release-keys`（vendor/vendor_dlkm/odm_dlkm）
  - 40+ 分区（apusys、audio_dsp、boot、ccu、modem、my_product、my_stock、odm、system、system_ext、vendor 等），`my_product` 1.27 GB、`my_stock` 4.01 GB、`odm` 2.37 GB、`system` 816 MB、`system_ext` 1.22 GB、`vendor` 1.08 GB（均 EROFS）
  - ROM 包 ID `b687c756c2f7632efde6a344edc52f79e001080e0dd9a284c4e4b0ead0f4b027`，实例 ID `7ba21e04-daf7-4aa4-ab6a-d07de14ff761`
- **客户机配置**：8 vCPU / arm64 / GSI 通用内核
- **运行时后端**：gVisor（UMK），kumquat 图形后端

### 复现步骤

1. 在 AndVM 0.0.11 BETA(14) 中导入 realme RMX6688 Android 15 OTA 固件（来源绑定 MATCHED）。
2. ROM 适配、分区展开、镜像构建、发布等前置准备流程全部正常完成。
3. 点击「启动」。
4. 虚拟机启动超 10 分钟未检测到系统启动完成，用户选择停止并上报日志。

### 期望行为

Android 15 guest 正常启动到桌面（桌面观察/开机广播完成）。

### 实际行为

启动 10 分钟后仍未到桌面，看门狗（600s）终止进程（SIGTERM，exitCode 143）。**客户机内 `mediaserver`（uid 1013）在启动后约 84 秒发生 SIGSEGV 空指针崩溃**（`umk-first-crash-stacks.log`）：
- 信号：`signal 11 (SIGSEGV), code 1 (SEGV_MAPERR)`，`Cause: null pointer dereference`
- 进程：`/system/bin/mediaserver`，PID 19613，TID 19666，线程名 `OplusBinderMoni`
- 崩溃栈：`#00 pc 0000000000005ab0 /system_ext/lib64/liboplusbindermonitor.so (android::OplusBinderMonitor::threadLoop()+544)` → `#01 libutils.so android::Thread::_threadLoop` → `#02 libc.so __pthread_start` → `#03 libc.so __start_thread`
- 构建指纹：`realme/ossi/ossi:15/AP3A.240617.008/1757326725178:user/release-keys`
- 崩溃时间：`2026-12-14 08:28:55.605317704+0800`

**宿主侧媒体编解码探测失败**（`umk-run.log` / `umk-report.json` / `rom-runtime-evidence.json`）：
- `ANDVM_UMK_GSI_HOST_CODEC_PROBE state=unavailable binary=andvm-host-codec error="exit status 2"`
- `dlopen failed: library "libgralloc_extra_sys.so" not found: needed by /system/lib64/libEGL.so in namespace (default)`

**其它观察**：
- `OplusFeatureConfigManagerService` 加载了上百项 `oplus.software.radio.*` 等 Oplus 框架特性（`umk-first-crash-logcat.log`），证实该 ROM 是 realme（OPPO 系）深度定制系统。
- 宿主侧 GPU 正常：`hostGpu` Adreno 825，vulkan loader/physicalDevice 可用，gfxstream 初始化成功（`initializationMillis=382`），kumquat socket ready——问题不在 GPU/图形管道。
- 崩溃后 `ANDVM_UMK_GSI_DESKTOP_REALTIME_INPUT_FAIL` 频繁刷（`write /dev/input/event0: no such device or address`、`evdev touch move has no active slot`），说明系统已无正常输入设备响应。
- 部分 Oplus 可选 HAL 缺失（`/dev/oplus_consumer_ir`、`/dev/hbp_core`、`/dev/chg_test_kit`、`/dev/oplus_display`），`IConsumerIr/default`、`IOplusTouch/default`、`ICharger/default`、`IDisplayPanelFeature/default` 均为 unavailable——这些在 AndVM 下属预期缺失，但 `liboplusbindermonitor.so` 的空指针崩溃是致命的。
- 启动时间线检查点：`guest-entry` 0ms → `early-runtime-config-ready` 352ms → `servicemanager-probe-ready` 824ms → `framework-contracts-ready` 1040ms，前半程 GSI 配置（图形、音频、相机、网络、存储、SELinux、BPF、cgroups、hwbinder 等）均通过或 armed。

### 根因推测

realme（OPPO 系）定制 ROM 自带的 `liboplusbindermonitor.so`（OplusBinderMonitor 线程）在 AndVM gVisor/UMK 环境下执行 `threadLoop()` 时访问空指针，导致 `mediaserver` SIGSEGV。`OplusBinderMonitor` 是 Oplus 的 Binder 监控扩展，通常依赖宿主真实设备驱动与 Oplus 专属服务，在虚拟化环境中因缺少对应 Binder 目标/驱动设备而崩溃。这与已知的 Oplus 定制 ROM 在第三方 GSI/虚拟化环境下的兼容性问题一致。

另注意到宿主侧 `andvm-host-codec` 探测因 `libgralloc_extra_sys.so`（EGL 依赖）缺失而失败，可能影响媒体编解码能力，但与启动死亡的直接关联性待确认。

### 附件

完整日志包已打包，见下方链接（含 `failure-summary.txt`、`rom-info.txt`、`logs/umk-logcat.log`、`logs/umk-run.log`、`logs/umk-first-crash-logcat.log`、`logs/umk-first-crash-stacks.log`、`logs/umk-report.json`、`logs/rom-runtime-evidence.json`、`logs/rom-inventory.json`、`logs/rom-adaptation.plan.json`、`logs/rom-adaptation.events.jsonl`、`logs/rom-vendor-compatibility.json`、`logs/rom-framework-boot-contract.json`、`logs/rom-prepared-device.json`、`logs/host-gpu-exits/`、`logs/andbox/engine.log`、`logs/instance.json` 等）。

**ROM 下载**：`https://rbp01.realme.net/RMX6688/811_sign_RMX6688_11_A_OTA_0380_all_Qt92xR_10010111.zip`
