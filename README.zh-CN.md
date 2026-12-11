# IntelBTUnified 1.3.1 BE200 修正版

这是 `laguillo/IntelBTUnified` 的独立下游构建，不是 GitHub fork。源码、GPL-3.0-only 许可证和上游作者署名均保留。

本仓库针对本机 Intel BE200（USB `8087:0038`）的早期启动空回调崩溃做了最小修复，并生成仅含 `ibt-0291-*`
固件的裁切包。尚未替代 EFI 中的现有版本，也没有完成 5 次冷启动实机验证。

## 本版改动

1. `USBDeviceController::interruptPipeRead()` 超时后改用同步 `abort(IOUSBHostIOSource::kAbortSynchronous)`。
   原实现只做异步 `abort()` 就返回，栈上的 `InterruptResp` 和 completion 上下文可能在返回后仍被 USB 回调访问。
2. `free()` 释放 interrupt pipe 前同样等待 pending completion 结束，避免释放 `_hciLock` 后回调仍在执行。
3. `newHostDeviceRequest()` 通过 `forwardHostDeviceRequest()` 原子读取原函数指针；指针尚未就绪或 `self` 为空时返回
   `kIOReturnNotReady`，不再跳转到地址 0。
4. 版本号提升为 `1.3.1`，BE200 构建只打入 `ibt-0291-0291.sfi` 和 `ibt-0291-0291.ddc`。

详细崩溃分析见 [docs/NULL-CALLBACK-FIX.md](docs/NULL-CALLBACK-FIX.md)。

## 当前硬件

| 项目 | 值 |
| --- | --- |
| 平台 | macOS 26.7.4 Intel x86_64、OpenCore、Lilu 1.7.3 |
| 蓝牙硬件 | Intel BE200 / Misty Peak |
| USB ID | `8087:0038` |
| 固件 | `ibt-0291-0291.sfi` |
| Wi-Fi | `AirportItlwm.kext`，不使用 ForbiddenItlwm |
| 当前已安装版本 | `IntelBTUnified 1.3.0` |

## 产物

GitHub prerelease 资产：

```text
https://github.com/FateLightX/IntelBTUnified-BE200/releases/download/v1.3.1-be200.1/IntelBTUnified-1.3.1-BE200.zip
```

本机工作区裁切包：

```text
/Users/x/Documents/Codex/黑苹果/蓝牙/IntelBTUnified-1.3.1-BE200.zip
```

已观察到的摘要：

```text
SHA-256  c938791840762a177b19a1ee4a5ef605c0882aa401ad6f9dd816213e70203604
大小     723755 bytes
架构     x86_64
内核版本 1.3.1
固件     ibt-0291-0291.sfi / ibt-0291-0291.ddc
```

## 从源码构建

```sh
make deps
make clean
make FW='ibt-0291-*'
```

产物位于 `build/IntelBTUnified.kext`。切换 `FW` 前必须执行 `make clean`。

## 安装

1. 备份当前可启动 EFI。
2. 把 `IntelBTUnified.kext` 放到 `EFI/OC/Kexts/`。
3. 在 `Kernel -> Add` 中禁用原 `IntelBluetoothFirmware`、`IntelBTPatcher`、`BlueToolFixup`，只保留 `Lilu` 和
   `IntelBTUnified`。
4. 本机继续保留现有 NVRAM：`bluetoothExternalDongleFailed=00`，
   `bluetoothInternalControllerInfo=0000000000000000000000000000`，并在 `NVRAM -> Delete` 中列出两项。
5. 先做一次完全关机，再冷启动。

## 验证

```sh
kextstat | grep -Ei 'IntelBTUnified|lilu|IntelBluetooth|BlueTool'
ioreg -rc IntelBTUnified | grep -E 'VersionInfo|PatchedPages|Evictions|Revalidations'
ioreg -rc IntelBluetoothFirmware | grep fw_name
system_profiler SPBluetoothDataType | sed -n '1,20p'
ls -lt /Library/Logs/DiagnosticReports/Kernel-*.panic
```

修复的验证停止条件：

- 连续 5 次完全断电冷启动，不再出现 `Kernel trap at 0x0000000000000000`。
- BE200 固件显示 `ibt-0291-0291.sfi` 或 `(already running)`，蓝牙状态为 `On`。
- 至少完成 5 次睡眠/唤醒；不出现新的 `zfree_drop`、空回调或 USB 超时 panic。

如果仍出现同一 `RIP=0` panic，先用 `-ibtupatchoff` 连续冷启动 5 次，隔离 `deviceRequest` 钩子。

## 回滚

恢复备份的 EFI，或重新启用原来的三件套：

- `IntelBluetoothFirmware.kext`
- `IntelBTPatcher.kext`
- `BlueToolFixup.kext`

不要同时加载 `IntelBTUnified` 和原来的三件套。

## 许可

GPL-3.0-only。原始署名、许可证和固件许可证均保留在仓库中。
