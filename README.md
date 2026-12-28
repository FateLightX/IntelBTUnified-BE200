# IntelBTUnified BE200

`laguillo/IntelBTUnified` 的独立 BE200 下游构建（非 GitHub fork），用一个未签名的 Lilu 插件和固件驱动替代 `IntelBluetoothFirmware` + `IntelBTPatcher` + `BlueToolFixup`，面向 Intel BE200 蓝牙（USB `8087:0038`）与 macOS 12+（Intel x86_64、OpenCore）。

## 当前版本

- **版本：** 内核 `1.3.3`，预发布标签 `v1.3.3-be200.1`
- **下载：** [IntelBTUnified-1.3.3-be200.1-BE200.zip](https://github.com/FateLightX/IntelBTUnified-BE200/releases/download/v1.3.3-be200.1/IntelBTUnified-1.3.3-be200.1-BE200.zip) · [Release 页面](https://github.com/FateLightX/IntelBTUnified-BE200/releases/tag/v1.3.3-be200.1)
- **ZIP 大小 / SHA-256：** 724,186 bytes / `0895f1808398690425fe537eea90ab2f0922ba751d5dae12ea349e83053a7d9b`
- **Kext 二进制 SHA-256：** `dbffbd0293d2211dfd6a7d0e8d2be30631b8ec5de4eab92c70b8c522fc99406e`
- **Kext Mach-O UUID：** `296893AB-35F5-3A64-9911-4AEA6931DBC4`（重启后可在 `kextstat` 中核对）
- **固件：** 仅嵌入 `ibt-0291-0291.sfi` 和 `ibt-0291-0291.ddc`；固件文件未变
- **签名：** 未签名，安装前请备份可启动的 EFI

### 本版更新

- 移植上游 v1.3.3 `8442d1a`：中断回复结果改存驱动对象的 `mInterruptResp`，按请求序号 `mInterruptSeq` 匹配，超时/旧请求的迟到回复不再写入已失效的状态。
- 等待改为 `while (!mInterruptResp.completed)` 循环，消除“回复先于 `IOLockSleepDeadline` 到达导致假超时”的竞态。
- 释放控制器时 interrupt、bulk read、bulk write 三个管道统一使用同步 `kAbortSynchronous`，并在 `_hciLock` 内先使待完成请求失效。
- 保留本地 `forwardHostDeviceRequest()` 对空 `oldHostDeviceRequest` 的保护（官方上游包没有此保护），以及 v1.3.1 的 `-btlfxallowanyaddr` 掩码修复与可选 `-btlfxa2dpcheck`。
- 不含上游 issue #5 的睡眠唤醒恢复补丁（上游同样排除了）。

## 当前测试状态

- 环境：macOS 26.7.5（25G5511b）、Intel x86_64、OpenCore、Lilu 1.7.3，Wi-Fi 使用 `AirportItlwm`（不使用 ForbiddenItlwm）。
- 当前运行会话仍是上一版 `v1.3.1-be200.2`（UUID `E08F3248-7B2C-31A9-93EB-310C1D15F50D`），蓝牙 `On`，固件 `v17222 c17222`，`boot-args` 为空。
- `v1.3.3-be200.1` 已完成静态编译与包完整性验证；尚未写入 EFI，也未做本版的 5 次冷启动与 5 次睡眠/唤醒实机验收。上游 v1.3.3 仅在 AX210 上验证过一次冷启动和一次短睡眠。

## 安装 / 从上一版升级（OpenCore）

1. 备份当前可启动的 EFI。
2. 用新包中的 `IntelBTUnified.kext` 替换 `EFI/OC/Kexts/IntelBTUnified.kext`。本机当前 EFI 已只有这一个蓝牙驱动，通常无需改 `config.plist`。
3. 如果是从官方三件套首次迁移：在 `Kernel -> Add` 中移除 `IntelBluetoothFirmware`、`IntelBTPatcher`、`BlueToolFixup`，只保留 `Lilu` 和 `IntelBTUnified`，且 `IntelBTUnified` 必须放在 `Lilu` 之后。
4. 确认 NVRAM（`7C436110-AB2A-4BBB-A880-FE41995C9F82`）中有 `bluetoothExternalDongleFailed`（`00`）和 `bluetoothInternalControllerInfo`（14 字节全零），并把两个变量名加入同 GUID 的 `NVRAM -> Delete`。
5. 建议完全关机后再冷启动（固件未变，普通重启也可加载新 kext）。

重启后验证：

```sh
kextstat | grep -i IntelBTUnified
# 应显示版本 1.3.3、UUID 296893AB-35F5-3A64-9911-4AEA6931DBC4
ioreg -rc IntelBTUnified | grep -E 'VersionInfo|PatchedPages|Evictions|RevalidationFailures'
ioreg -rc IntelBluetoothFirmware | grep fw_name
system_profiler SPBluetoothDataType | grep -E 'State|Firmware Version'
```

`fw_name` 应显示 `ibt-0291-0291.sfi` 或 `(already running)`。

## 回滚

- 换回上一版 [v1.3.1-be200.2](https://github.com/FateLightX/IntelBTUnified-BE200/releases/tag/v1.3.1-be200.2) 的 `IntelBTUnified.kext` 并重启，或直接恢复备份的 EFI。
- 不要与官方三件套同时加载；也不要使用官方上游同名版本号的 kext 直接覆盖本仓库包（官方包没有本地 `forwardHostDeviceRequest` 空指针保护）。
- 若使用 ForbiddenItlwm 的 `BTLEAdvFixup`：添加 `-ibtupatchoff`，并把 `IntelBTUnified` 放在 `BTLEAdvFixup` 之前。

## 可选：AirPods 已连接但没有声音

`-btlfxa2dpcheck` 默认关闭。只有 W1/H1/H2 芯片的 AirPods 或 Beats 能连接但无声时，才把它加入 `boot-args`。在当前 macOS 26.7.5（25G5511b）的 `/usr/sbin/bluetoothd` 中，macOS 14+ 模式实测命中一次（偏移 `0x45c58d`）；上游未在真实 Apple 耳机上验证。重启后检查 `sudo dmesg | grep -i a2dp`。除非确实需要，不要同时启用 `-btlfxallowanyaddr`。

## 已知限制

- 本版不解决睡眠唤醒后 `bluetoothd` 未重新接管 USB 传输导致的蓝牙失效；遇到时在控制中心关闭再开启蓝牙。
- Tahoe 下新 BLE 鼠标/键盘配对在没有 `BTLEAdvFixup` 时不保证完成。
- 上游只实测过 AX210，BE200 兼容性仍需本机持续验证。

## 从源码构建

```sh
make deps
make clean
make FW='ibt-0291-*'
```

切换 `FW` 前必须先执行 `make clean`。`make dist` 只生成 AX210-AX211/full 包，不用于 BE200-only 发布。

## 详情与许可

- [CHANGELOG.md](CHANGELOG.md)
- [docs/NULL-CALLBACK-FIX.md](docs/NULL-CALLBACK-FIX.md)
- 上游与致谢：[laguillo/IntelBTUnified](https://github.com/laguillo/IntelBTUnified)（源自 OpenIntelWireless `IntelBluetoothFirmware` / `IntelBTPatcher` 与 acidanthera `BlueToolFixup`、`Lilu`、`MacKernelSDK`）。
- 许可：**GPL-3.0-only**（[LICENSE](LICENSE)）。
