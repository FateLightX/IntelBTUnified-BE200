# BE200 早期启动空回调修复

## 结论

2026-12-11 的两次崩溃都不是 AMD PPLIB，也不是 APFS。panic 为内核指令页故障：

```text
Kernel trap at 0x0000000000000000, type = 14=page fault
RIP: 0x0000000000000000
Fault CR2: 0x0000000000000000
Error code: 0x0000000000000010
```

`error code` 的第 4 位表示 instruction fetch，内核实际试图从地址 0 取指令。对应到栈帧：

```text
0xffffff8000da496d = _panic + 0x81
0xffffff80006d5cca = _kernel_trap + 0xdca
0xffffff80004eb971 = _hndl_alltraps + 0x131
```

panic 栈只保留陷阱处理链，真正发起空调用或异步回调的驱动栈没有保存。

## 时间线

- panic uptime：`1092442741 ns`，约 `1.092 秒`。
- 最后一次 kext 启动记录：`usb.!UHub 1.2`，约 `0.873 秒`。
- 成功启动的同序日志显示：Intel BE200 `8087:0038` 约在 `0.946 秒`枚举并选择配置。
- 崩溃点在 Intel USB 蓝牙和多个 USB Hub 的初始化窗口内。

## 代码问题

`USBDeviceController::interruptPipeRead()` 原先使用栈上的 `IOUSBHostCompletion` 和 `InterruptResp`：

```cpp
IOUSBHostCompletion comple;
InterruptResp interrupResp;
comple.parameter = &interrupResp;
m_pInterruptReadPipe->io(mReadBuffer, length, &comple, 0);
```

超时路径只调用：

```cpp
m_pInterruptReadPipe->abort();
```

默认的 `kAbortAsynchronous` 会立即返回，但被中止的 USB 请求仍可能稍后执行 completion。此时
`interrupResp` 所在栈帧已经销毁，回调可能把损坏的内存解释为 action/parameter，表现为空函数调用或
`RIP=0`。

本版改为：

```cpp
m_pInterruptReadPipe->abort(IOUSBHostIOSource::kAbortSynchronous);
```

同步 abort 在被中止的 I/O 完成并执行回调后才返回，因此栈上下文可以安全销毁。`free()` 也使用同步 abort，
保证释放 `_hciLock` 前没有待完成回调。

### v1.3.3 成员缓冲 + 序号方案（2026-12-28 起）

从 `v1.3.3-be200.1` 起，`interruptPipeRead()` 不再把栈上的 `InterruptResp` 指针传给回调，而是采用上游 `v1.3.3`
（`8442d1a`）的对象成员缓冲 `mInterruptResp` 与单调递增序号 `mInterruptSeq`：

- completion 的 `parameter` 改为请求序号值（非指针），回调只在序号与当前 `mInterruptSeq` 一致且尚未完成时写入
  `mInterruptResp` 并唤醒等待者；超时的旧请求回复会被直接忽略。
- 等待改为 `while (!mInterruptResp.completed)` 循环，消除“回复先于 `IOLockSleepDeadline` 到达导致漏唤醒”的竞态。
- 超时或 `free()` 时在 `_hciLock` 保护下递增 `mInterruptSeq` 使旧请求失效，然后释放锁并执行同步 `abort`。
- `free()` 对 interrupt、bulk read、bulk write 三个管道统一使用 `kAbortSynchronous`，并在释放 `_hciLock` 前完成。

`src/IntelBTUnified.cpp` 中的 `forwardHostDeviceRequest()` 空指针保护不受影响，继续保留。

## 第二层保护

`newHostDeviceRequest()` 现在通过 `forwardHostDeviceRequest()` 读取原函数指针：

```cpp
auto original = __atomic_load_n(&oldHostDeviceRequest, __ATOMIC_ACQUIRE);
if (!that || !original)
    return kIOReturnNotReady;
```

即使 Lilu 路由尚未就绪、路由失败或状态异常，也不会再执行地址 0。该保护主要防止空指针，不替代对真实根因的冷启动验证。

## 当前部署状态（2026-12-28）

- 当前系统为 macOS 26.7.5（25G5511b）；当前运行会话仍加载 `v1.3.1-be200.2`，`kextstat` UUID 为
  `E08F3248-7B2C-31A9-93EB-310C1D15F50D`，蓝牙状态 `On`、固件 `v17222 c17222`，`boot-args` 为空。
- 新构建的 `v1.3.3-be200.1` 内核二进制 SHA-256 为
  `dbffbd0293d2211dfd6a7d0e8d2be30631b8ec5de4eab92c70b8c522fc99406e`，Mach-O UUID 为
  `296893AB-35F5-3A64-9911-4AEA6931DBC4`，`Info.plist` 版本为 `1.3.3`。
- `v1.3.3-be200.1` **尚未写入 EFI**，也没有执行冷启动或睡眠/唤醒测试。

## 验证边界

已完成：

- x86_64 release 编译成功。
- Mach-O 显示 `kext bundle x86_64`。
- `Info.plist` 版本为 `1.3.3`，包含 `IntelBluetoothFirmware_0038` personality。
- BE200 包只包含 `ibt-0291-0291.sfi` 和 `ibt-0291-0291.ddc`。
- ZIP 完整性检查通过。
- v1.3.3-be200.1 已移植上游 v1.3.3 的 `8442d1a` 中断回调修复，并保留本地 `forwardHostDeviceRequest` 空指针保护。

尚未完成：

- 尚未替换 EFI 并在重启加载 v1.3.3-be200.1 后确认运行时 UUID。
- 尚未执行或归档 5 次完全断电冷启动与 5 次睡眠/唤醒验收。

因此本版本是“针对已识别空回调路径的修复构建”，不能提前宣称已经在实机上永久解决。

## 安装后的停止条件

每次冷启动后检查最新 `Kernel-*.panic`。连续 5 次不再出现 `RIP=0` 才进入睡眠/唤醒阶段；如果同一签名复现，
先用 `-ibtupatchoff` 排除 IntelBTPatcher 的 `deviceRequest` 钩子，再用 `-ibtoff` 完全停用该 kext。
