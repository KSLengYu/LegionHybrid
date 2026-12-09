# LegionHybrid

[中文](README.zh-CN.md)

Dual-GPU hotplug, boot/shutdown orchestration, and display daemon for Lenovo Legion 5 Pro 2025 (`15IAX10`, Arrow Lake-HX iGPU `8086:7D67` + RTX 5070 Laptop `10de:2D58`) running macOS 26.7.3 (`25G342`) in BIOS Hybrid mode.

Source and build scripts only; no prebuilt `.kext` or Mach-O binaries are included.

## Repository layout

- **kext/** (`com.kslengyu.LegionHybrid`, `0.3.0`): XNU kext for EC `REJF(2)` / `RP01` `LDIS` guards, `PON_`/`L23D` power-on with 2.0 s `DLLA` rollback, PCI rescan, and an experimental `IOACPIPlatformDevice` bridge for `NVRM` `nvrtd3=1`.
- **daemon/** (`com.kslengyu.legionhybrid.*`): **xegfx-displayd.m**, **legion-dgpu**, **xegfx-desktop-on**, **autostart-boot.sh**, **shutdown-quiesce.sh**, LaunchDaemon plists, and **install.sh** / **uninstall.sh** (unloads legacy `org.local.xegfx-*` daemons before installing).
- **patches/**: **hybrid_plugin_wip.patch** against `WTLIntelGfx` `plugin/` for dual-display `NVRMNVDAFramebuffer` detection, `WindowServer` weak-device fallback, and RTD3 wake coordination.

## Requirements

- [WTLIntelGfx](https://github.com/KSLengYu/WTLIntelGfx) (`v0.5` pure iGPU base for `XeGfxIntelFB`, `XeGfxAccel`, and `XeMTLDriver`).
- NullMoth `NVRM 3.0` (`_nvDPLibSetAdaptiveSync` 1-byte `0x403a84: 0x41 -> 0xc3` patch), `NVAccel 3.0`, `NVRMFB 3.0` (`headOff`/`wake` VBlank unregister trampoline), `NVRMAGDC 0.1`, and `NVMTLDriver`.
- OpenCore ACPI patches converting module-level `Store` statements (`_SB.PGPI.SBRG`, `PC00.RP01.{RSTG,PWRG,WAKG}`) to `Method`s.

## Build and install

Build **LegionHybrid.kext**:

```bash
SDKROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX15.4.sdk bash kext/build.sh
```

Build and install **xegfx-displayd**, CLI helpers, and LaunchDaemons:

```bash
sudo bash daemon/install.sh
```

## Observed status on test hardware

- Cold-boot dGPU bring-up (`legion-dgpu on`): `DLLA=1 at poll #1`, PCI `10de:2d58` enumerated at poll #4, external `2560x1440 @ 200 Hz` + internal `1920x1200 @ 165 Hz` HiDPI online; 5 consecutive `shutdown -r now` runs finished in `9.26 s`, `2.63 s`, `10.30 s`, `12.09 s`, `13.61 s` with `0` `.shutdownStall` and `0` panics.
- Idle OLED 0-nit panel blanking (`debug.xeintelfb_blank=1`) verified in **xegfx-displayd** after 301 s idle with wake on input.

## Known issues and unverified work

- `RTD3` dynamic 0W (`D0 <-> D3cold`) cycling in **LegionHybrid 0.3.0** is loaded (`hooked=1`) while docked at `D0 (off=0, on=0)`, and has not completed unplug -> `D3cold` -> dGPU app / replug wake testing.
- **patches/hybrid_plugin_wip.patch** was diffed against `WTLIntelGfx` `v0.4` and has not been re-applied and test-built on `v0.5` yet.
- Mid-session external monitor hotplug/unplug, OBS recording drop checks, and 3-display Sidecar + blur window drag on `v0.5` remain unverified.
- No DP/HDMI audio on RTX 5070 (`10de:22eb`), no system S3/S0ix sleep/wake (`pmset sleep 0`), and external 10-bit/HDR/VRR remain disabled.

## Credits and license

- `watchthelight` ([watchthelight-labs/WTLHybridGfx](https://github.com/watchthelight-labs/WTLHybridGfx)): original `LegionHybrid` ACPI/PCI base (`BSD-2-Clause`).
- `KSLengYu`: **LegionHybrid 0.3.0** hardware safety guards, RTD3 bridge, **xegfx-displayd**, boot/shutdown daemons, and **legion-dgpu**.

Repository files follow **BSD-2-Clause** ([LICENSE](LICENSE) and [NOTICE](NOTICE)). Applying **patches/hybrid_plugin_wip.patch** to `WTLIntelGfx/plugin/` produces plugin code governed by `PolyForm-Noncommercial-1.0.0`.
