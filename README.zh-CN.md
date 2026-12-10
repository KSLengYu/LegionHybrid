# LegionHybrid

[English](README.md)

面向 Lenovo Legion 5 Pro 2025（`15IAX10`，Arrow Lake-HX 核显 `8086:7D67` + RTX 5070 Laptop `10de:2D58`）的 macOS 26.7.3（`25G342`）BIOS Hybrid 双显热插拔、启停编排与显示守护仓库。

仓库仅包含源码与构建脚本，不附带预编译 `.kext` 或 Mach-O 二进制文件。

## 仓库结构

- **kext/**（`com.kslengyu.LegionHybrid`，`0.3.0`）：提供 `EC REJF(2)` / `RP01` `LDIS` 预检、`PON_`/`L23D` 上电及 2.0 秒 `DLLA` 超时回滚、PCI 重枚举，以及 `NVRM` `nvrtd3=1` 实验性 `IOACPIPlatformDevice` 桥接。
- **daemon/**（`com.kslengyu.legionhybrid.*`）：包含 **xegfx-displayd.m**、**legion-dgpu**、**xegfx-desktop-on**、**autostart-boot.sh**、**shutdown-quiesce.sh**、LaunchDaemon plist，以及 **install.sh** / **uninstall.sh**（安装前会自动卸载旧版 `org.local.xegfx-*` 服务）。
- **patches/**：**hybrid_plugin_wip.patch**（针对 `WTLIntelGfx` `plugin/` 的双显 `NVRMNVDAFramebuffer` 检测、`WindowServer` 弱设备回退与 RTD3 唤醒补丁）。

## 前置依赖

- [WTLIntelGfx](https://github.com/KSLengYu/WTLIntelGfx)（`v0.5` 纯核显版本，提供 `XeGfxIntelFB`、`XeGfxAccel` 与 `XeMTLDriver`）。
- NullMoth `NVRM 3.0`（带 `_nvDPLibSetAdaptiveSync` `0x403a84: 0x41 -> 0xc3` 补丁）、`NVAccel 3.0`、`NVRMFB 3.0`（`headOff`/`wake` VBlank 跳板）、`NVRMAGDC 0.1` 与 `NVMTLDriver`。
- OpenCore ACPI 补丁：将 `_SB.PGPI.SBRG` 与 `PC00.RP01.{RSTG,PWRG,WAKG}` 的模块顶层 `Store` 转换为 `Method`。

## 构建与安装

编译 **LegionHybrid.kext**：

```bash
SDKROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX15.4.sdk bash kext/build.sh
```

编译并安装 **xegfx-displayd**、CLI 工具与 LaunchDaemon：

```bash
sudo bash daemon/install.sh
```

## 实机已验证状态

- 冷启动独显热插拔（`legion-dgpu on`）：`DLLA=1 at poll #1`，poll #4 枚举出 `10de:2d58`，外接 `2560x1440 @ 200 Hz` 与内建 `1920x1200 @ 165 Hz` HiDPI 同时点亮；连续 5 次 `shutdown -r now` 断联耗时 `9.26 s`、`2.63 s`、`10.30 s`、`12.09 s`、`13.61 s`，`0` `.shutdownStall`、`0` Panic。
- **xegfx-displayd** 的闲置 301 秒 `0-nit` 熄屏（`debug.xeintelfb_blank=1`）与输入唤醒已在实机日志验证。

## 已知问题与待验证项

- **LegionHybrid 0.3.0** 的 `RTD3` 动态 0W（`D0 <-> D3cold`）已在无外屏启动后跑通 3 轮断电/唤醒闭环（`off=3`、`on=3`、`rollbacks=0`，唤醒 `531-539 ms`），包含 `D3cold` 下直接拉起 Metal 负载（`bench_mtl` `ws_quads 60.00 ms`）与插回外接 DP 热唤醒（恢复 `200.0 Hz`、`nvaccel_iop_flip=1`）。
- **patches/hybrid_plugin_wip.patch** 已对齐 `WTLIntelGfx` `v0.5`（`803a0ff`）并完成 `NVMTLDriver` / `XeMTLDriver` 编译校验；已插外屏拔掉后重进 `D3cold`、OBS 录制掉帧确认以及随航 + 双屏在 `v0.5` 上的重载拖动尚待验证。
- 无外屏冷启动 `boot_age=66s` 自动上电阶段发生过 1 次 `LegionCpuPower`（`0.4.2`）`mp_rv_action (19/20)` Panic；开机稳态后手动上电及 3 轮 `D3cold/D0` 循环无异常。
- RTX 5070 DP/HDMI 音频（`10de:22eb`）未接通；整机 S3/S0ix 睡眠关闭（`pmset sleep 0`）；外接屏 10-bit/HDR/VRR 保持关闭。

## 署名与许可证

- `watchthelight`（[watchthelight-labs/WTLHybridGfx](https://github.com/watchthelight-labs/WTLHybridGfx)）：原 `LegionHybrid` ACPI/PCI 基础实现（`BSD-2-Clause`）。
- `KSLengYu`：**LegionHybrid 0.3.0** 硬件安全护栏与 RTD3 桥接、**xegfx-displayd**、开关机守护及 **legion-dgpu**。

本仓库代码按 **BSD-2-Clause** 授权（见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)）。将 **patches/hybrid_plugin_wip.patch** 合入 `WTLIntelGfx/plugin/` 后的插件源码与产物仍受 `PolyForm-Noncommercial-1.0.0` 约束。
