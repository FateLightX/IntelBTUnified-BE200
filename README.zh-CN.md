# IntelBTUnified 1.3.1 BE200 修正版（v1.3.1-be200.2）

这是 `laguillo/IntelBTUnified` 的独立下游构建，不是 GitHub fork。源码、GPL-3.0-only 许可证和上游作者署名均保留。

本仓库针对本机 Intel BE200（USB `8087:0038`）的早期启动空回调崩溃做了最小修复，并生成仅含 `ibt-0291-*`
固件的裁切包。本版 v1.3.1-be200.2 在保留 BE200 修复的基础上，合入上游 IntelBTUnified v1.3.1 的两项代码更新。
2026-12-17 已将 `v1.3.1-be200.2` 二进制写入当前 EFI；当前运行会话是在替换前启动的，重启后才会加载新二进制。
本轮没有替本版重新执行 5 次完全断电冷启动和 5 次睡眠/唤醒验收。

## 本版改动

1. `USBDeviceController::interruptPipeRead()` 超时后改用同步 `abort(IOUSBHostIOSource::kAbortSynchronous)`。
   原实现只做异步 `abort()` 就返回，栈上的 `InterruptResp` 和 completion 上下文可能在返回后仍被 USB 回调访问。
2. `free()` 释放 interrupt pipe 前同样等待 pending completion 结束，避免释放 `_hciLock` 后回调仍在执行。
3. `newHostDeviceRequest()` 通过 `forwardHostDeviceRequest()` 原子读取原函数指针；指针尚未就绪或 `self` 为空时返回
   `kIOReturnNotReady`，不再跳转到地址 0。
4. 内核版本保持 `1.3.1`（与上游 v1.3.1 对齐），下游释放标签为 `v1.3.1-be200.2`；BE200 构建只打入
   `ibt-0291-0291.sfi` 和 `ibt-0291-0291.ddc`。
5. 合入上游 v1.3.1 提交 `84bc2aa`：修复 `-btlfxallowanyaddr` 补丁的替换掩码，保留原 `call` 目标。
6. 合入上游 v1.3.1 提交 `0cb14b1`：新增默认关闭的 `-btlfxa2dpcheck`。AirPods/Beats（W1/H1/H2）出现已连接但
   A2DP 无声时，可用该启动参数启用 Fast-Connect A2DP gate 修复。

详细崩溃分析见 [docs/NULL-CALLBACK-FIX.md](docs/NULL-CALLBACK-FIX.md)。

`-btlfxa2dpcheck` 默认关闭，不应为“预防”而默认启用。当前 macOS 26.7.4（25G429）的 `/usr/sbin/bluetoothd`
中目标模式实测命中 1 次（偏移 `0x45c58d`）；上游未在真实 Apple 耳机上验证该补丁，只在出现“已连接但没声音”时启用。

## 当前硬件

| 项目 | 值 |
| --- | --- |
| 平台 | macOS 26.7.4 Intel x86_64、OpenCore、Lilu 1.7.3 |
| 蓝牙硬件 | Intel BE200 / Misty Peak |
| USB ID | `8087:0038` |
| 固件 | `ibt-0291-0291.sfi` |
| Wi-Fi | `AirportItlwm.kext`，不使用 ForbiddenItlwm |
| EFI 中的版本 | `IntelBTUnified 1.3.1`（v1.3.1-be200.2，等待重启加载） |
| 当前运行会话 | 启动前加载的 v1.3.1-be200.1（`kextstat` UUID `B82E66C3-FDF8-3631-BC0F-BD6CBDA1DE7C`） |
| 重启后新二进制 UUID | `E08F3248-7B2C-31A9-93EB-310C1D15F50D` |
| boot-args | 空；未启用 `-btlfxa2dpcheck` |

## 产物

旧版 v1.3.1-be200.1 回滚包（GitHub prerelease）：

```text
https://github.com/FateLightX/IntelBTUnified-BE200/releases/tag/v1.3.1-be200.1
```

本版 v1.3.1-be200.2 GitHub 预发布：

```text
https://github.com/FateLightX/IntelBTUnified-BE200/releases/tag/v1.3.1-be200.2
```

下载资产：

```text
https://github.com/FateLightX/IntelBTUnified-BE200/releases/download/v1.3.1-be200.2/IntelBTUnified-1.3.1-be200.2-BE200.zip
```

本版 v1.3.1-be200.2 工作区裁切包（与 GitHub 资产 SHA-256 相同）：

```text
/Users/x/Documents/Codex/黑苹果/蓝牙/IntelBTUnified-1.3.1-be200.2-BE200.zip
```

本版摘要：

```text
zip SHA-256     0d6ba1c14deddc6dfe7c82868a8f86180e0705e1eb12b01197c213283c4defa1
zip 大小        724119 bytes
二进制 SHA-256  db36e6643cccb3f2b11a65a3daaf034df8b9db94ecc24bde76065d4a2cc3abbc
二进制大小      788488 bytes
架构            x86_64
内核版本        1.3.1
固件            ibt-0291-0291.sfi / ibt-0291-0291.ddc
```

上游合并来源：`laguillo/IntelBTUnified` `v1.3.1`（`35e3363`），只取 `84bc2aa` 和 `0cb14b1` 两项代码改动，
保留本地提交 `3f60de3`。固件与上游 v1.3.0/v1.3.1 相同，没有更新。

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

重启后 `kextstat` 中的 `IntelBTUnified` 应显示新二进制 UUID `E08F3248-7B2C-31A9-93EB-310C1D15F50D`；看到
`B82E66C3-FDF8-3631-BC0F-BD6CBDA1DE7C` 表示仍在运行重启前加载的旧二进制。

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
