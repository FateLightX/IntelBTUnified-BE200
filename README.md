# IntelBTUnified BE200

这是 `laguillo/IntelBTUnified` 的独立 BE200 下游构建，不是 GitHub fork。它用一个未签名的 Lilu 插件和固件驱动替代 `IntelBluetoothFirmware` + `IntelBTPatcher` + `BlueToolFixup`，适用于 macOS 12+、Intel x86_64、OpenCore。

## 当前版本

- **版本：** 内核 `1.3.1`，Release 标签 `v1.3.1-be200.2`（Pre-release）
- **下载：** 从 [Releases](../../releases/tag/v1.3.1-be200.2) 下载 `IntelBTUnified-1.3.1-be200.2-BE200.zip`
- **ZIP 大小 / SHA-256：** 724,119 bytes / `0d6ba1c14deddc6dfe7c82868a8f86180e0705e1eb12b01197c213283c4defa1`
- **Kext 二进制 SHA-256：** `db36e6643cccb3f2b11a65a3daaf034df8b9db94ecc24bde76065d4a2cc3abbc`
- **硬件：** Intel BE200 蓝牙（`8087:0038`）
- **固件：** 仅嵌入 `ibt-0291-0291.sfi` 和 `ibt-0291-0291.ddc`；固件文件与上游 v1.3.1 相同，没有更新
- **更新：** 保留 BE200 USB interrupt completion 和 `IOUSBHostDevice::deviceRequest` 空回调加固；合入上游 v1.3.1 的 `84bc2aa`（`-btlfxallowanyaddr` 掩码修复）与 `0cb14b1`（可选 `-btlfxa2dpcheck`）

该 kext **未签名**，请保留可启动的 EFI 备份用于回滚。

## 当前测试环境

- macOS 26.7.4（25G429）、Intel x86_64、OpenCore、Lilu 1.7.3，Wi-Fi 使用 `AirportItlwm`
- 当前 EFI 已写入 `v1.3.1-be200.2`；重启后 `kextstat` 应显示 Mach-O UUID `E08F3248-7B2C-31A9-93EB-310C1D15F50D`
- `boot-args` 为空，未启用 `-btlfxa2dpcheck`

## 安装（OpenCore）

1. 备份可启动的 EFI。
2. 把 `IntelBTUnified.kext` 复制到 `EFI/OC/Kexts/`。
3. 在 `config.plist` -> `Kernel` -> `Add` 中移除 `IntelBluetoothFirmware`、`IntelBTPatcher`、`BlueToolFixup`；保留 `Lilu`，并把 `IntelBTUnified` 加在 `Lilu` 之后。
4. 在 `NVRAM` -> `Add`（`7C436110-AB2A-4BBB-A880-FE41995C9F82`）中设置 `bluetoothExternalDongleFailed` = `00`、`bluetoothInternalControllerInfo` = 14 字节全零；两个变量名都加入同 GUID 的 `NVRAM` -> `Delete`。
5. 重启后检查：

```sh
kextstat | grep -Ei 'IntelBTUnified|lilu'
ioreg -rc IntelBTUnified | grep -E 'VersionInfo|PatchedPages|Evictions|RevalidationFailures'
ioreg -rc IntelBluetoothFirmware | grep fw_name
system_profiler SPBluetoothDataType | grep -E 'State|Firmware Version'
```

`fw_name` 应显示 `ibt-0291-0291.sfi` 或 `(already running)`。

## 可选：AirPods 已连接但没有声音

`-btlfxa2dpcheck` 默认关闭。只有 W1/H1/H2 芯片的 AirPods 或 Beats 能连接但无声时，才把它加入 `boot-args`。在当前 macOS 26.7.4（25G429）的 `/usr/sbin/bluetoothd` 中，macOS 14+ 模式实测命中一次（偏移 `0x45c58d`）；上游尚未用真实 Apple 耳机验证。重启后检查 `sudo dmesg | grep -i a2dp`。除非确实需要，不要同时启用 `-btlfxallowanyaddr`。

## 限制与回滚

- 上游只实测过 AX210；BE200 在驱动表内且本构建只包含 BE200 固件，但上游没有对 BE200 做硬件验证。
- `v1.3.1-be200.2` 的完整 5 次冷启动和 5 次睡眠/唤醒验收尚未完成。
- 睡眠唤醒后蓝牙可能失效，需要关闭再开启蓝牙。
- Tahoe 下新 BLE 鼠标/键盘配对没有 `BTLEAdvFixup` 时不保证完成。
- 不要与原三件套同时加载。若使用 ForbiddenItlwm 的 `BTLEAdvFixup`，添加 `-ibtupatchoff`，并把 `IntelBTUnified` 放在 `BTLEAdvFixup` 之前。

## 从源码构建

```sh
make deps
make clean
make FW='ibt-0291-*'
```

切换 `FW` 前必须先执行 `make clean`。`make dist` 只生成上游风格的 AX210/full 包，不用于 BE200-only 发布。

## 详情与许可

- [CHANGELOG.md](CHANGELOG.md)
- [docs/NULL-CALLBACK-FIX.md](docs/NULL-CALLBACK-FIX.md)
- 基于 [laguillo/IntelBTUnified](https://github.com/laguillo/IntelBTUnified)，其上游源自 OpenIntelWireless `IntelBluetoothFirmware` / `IntelBTPatcher` 与 acidanthera `BlueToolFixup`、`Lilu`、`MacKernelSDK`。
- 许可：**GPL-3.0-only**（[LICENSE](LICENSE)）。
