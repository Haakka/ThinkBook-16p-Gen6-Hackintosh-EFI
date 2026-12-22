# ThinkBook 16p Gen 6 (Ryzen 9 9955HX + RTX 5060) Hackintosh EFI

OpenCore EFI configuration for **Lenovo ThinkBook 16p Gen 6 ADR (`21U1`)** powered by **AMD Ryzen 9 9955HX** and **NVIDIA GeForce RTX 5060 Laptop GPU**.

适用于 **联想 ThinkBook 16p Gen 6 ADR（`21U1`）**（AMD Ryzen 9 9955HX + NVIDIA GeForce RTX 5060 Laptop GPU）的黑苹果 OpenCore EFI 配置。

[中文](#中文说明) · [English](#english)

| 项目 / Item | 版本 / Value |
| :--- | :--- |
| **OpenCore** | `1.0.9` (`REL-109-2026-11-08`) |
| **已验证系统 / Tested macOS** | macOS 15.8.3 Sequoia (`24H241`) *(含 macOS 26 Tahoe 兼容项 / Tahoe-ready entries included)* |
| **SMBIOS** | `MacPro7,1` *(三码已脱敏，使用前请自行生成 / Sanitized — generate your own)* |
| **BIOS 版本 / BIOS Version** | `SKCN15WW` |

> **⚠️ 重要提示 / Important Notice**
> 1. **务必重新生成三码（SMBIOS）**：本仓库中的 `config.plist` 已清空/占位替换 `SystemSerialNumber`、`MLB`、`SystemUUID` 与 `ROM`。使用前请务必用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 或 [OCAuxiliaryTools](https://github.com/ic005k/OCAuxiliaryTools) 生成全新的 `MacPro7,1` 信息，避免 Apple ID / iServices 冲突。
> 2. **NVIDIA RTX 5060 显卡驱动**：本 EFI 配合 **NullMoth** NVIDIA 显卡驱动（`NVRM` / `NVRMFB` / `NVAccel` / `NVRMAGDC`）实现 Metal 3 加速与 240Hz HiDPI 显示，驱动本体需单独安装在 macOS 系统中；EFI 内已包含配套引导参数、`NMTrust.kext`、`IONDRVSupport` 屏蔽项以及 `NullMothSafe.efi` 安全启动/卸载工具。
> 3. **温控与风扇工具**：EFI 内置了 `ThinkBookFan.kext` (v2.0.0)，建议搭配配套项目 [**Haakka/ThinkBookControl**](https://github.com/Haakka/ThinkBookControl) 使用，可实现原生的风扇曲线、功耗墙与 9955HX 调优。

---

## 中文说明

### 硬件配置

| 组件 | 规格 | 驱动 / 配置说明 |
| :--- | :--- | :--- |
| **机型** | Lenovo ThinkBook 16p Gen 6 ADR (`21U1`) | BIOS `SKCN15WW` |
| **处理器** | AMD Ryzen 9 9955HX（16 核 32 线程，Zen 5） | AMD Vanilla 内核补丁 + `AMDRyzenCPUPowerManagement` + `SMCAMDProcessor` + `ForgedInvariant` |
| **内存** | 48 GB DDR5 | 正常识别 |
| **独立显卡** | NVIDIA GeForce RTX 5060 Laptop GPU (8 GB, `10DE:2D59`) | 需配合 NullMoth 驱动（Metal 3，支持内屏 240Hz HiDPI 与外接显示） |
| **核显** | AMD Radeon Graphics (`1002:13C0`) | 通过 `DeviceProperties` (`disable-gpu`) 屏蔽 |
| **内屏** | 16" `MNG007DA6-2`（3840×2400，1920×1200 HiDPI @ 240Hz） | 配合 `nvfbhidpi=1` 与 `BrightnessKeys.kext` |
| **声卡** | Realtek ALC287 (`10EC:0287`) | `AppleALC.kext`（`layout-id = 18`）+ `SimpleHDA.kext`（macOS 26 Tahoe 预留） |
| **无线网卡** | MediaTek MT7925 (Wi-Fi 7) | `WTLWireless.kext` v0.15.5 + `WTLWirelessNativeSequoia.kext`（原生 Wi-Fi 菜单） |
| **蓝牙** | MediaTek MT7925 Bluetooth (`0489:E111`) | `BlueToolFixup.kext` + `WTLWirelessBt.kext` + `LegionBtFix.kext`（Tahoe 预留） |
| **硬盘** | 双 NVMe SSD（KIOXIA EXCERIA PRO / PLUS G3 2TB） | `NVMeFix.kext` |
| **键盘 / 触控板** | 内置 PS/2 键盘 + I2C HID 触控板 | `VoodooPS2Controller`（仅键盘）+ `VoodooI2C` + `VoodooI2CHID` (`-vi2c-force-polling`) |
| **USB / 摄像头** | AMD XHCI 控制器 + AzureWave 摄像头 (`13D3:54BF`) | `USBToolBox.kext` + `UTBDefault.kext`（附带自定义 `UTBMap.kext` 可按需启用） |
| **电池与温控** | 电池电量读取 + Lenovo WMI EC 风扇桥接 | `SMCBatteryManager.kext` + `ThinkBookFan.kext`（配合 [ThinkBookControl](https://github.com/Haakka/ThinkBookControl)） |

### 核心定制亮点

1. **`MmioSplitFix.efi`（`LoadEarly`）**：将 21U1 固件中 1 GB 的 `0xC0000000` MMIO 区域切分，仅保留 `0xFD000000-0xFFFFFFFF`（48 MB，包含 AMD FCH / IOAPIC / SPI）进入 `MmioWhitelist`，配合 `DevirtualiseMmio=true` 稳定引导。
2. **专用 ACPI 补丁**：
   - `SSDT-ALIBFix.aml` + `ALIB -> XLIB` 重命名：修复固件 `ALIB` 在 macOS 下无返回值问题。
   - `SSDT-FixShutdown.aml` + `_PTS -> ZPTS` 重命名：关机前清理 `XHC0`/`XHC1`/`XHC2` PME 状态，修复 S5 关机变重启或卡死问题。
   - `SSDT-EC.aml`、`SSDT-PLUG-ALT.aml`、`SSDT-HPET.aml`（含 IRQ 补丁）、`SSDT-USB-Reset.aml`、`SSDT-USBX.aml`、`SSDT-XOSI.aml`。
3. **MT7925 原生 Wi-Fi 提示**：`WTLWirelessNativeSequoia.kext` 的原生网络接口与系统版本 ABI 强相关（当前匹配 macOS **15.8.3 / `24H241`**，Darwin `24.6.0`）。若使用其他小版本 macOS，请替换对应版本的 `WTLWireless` 原生插件或在启动参数中切换前端模式。
4. **安全恢复工具**：OpenCore 引导菜单内置 `NullMothSafe.efi`（提供「单次无 N 卡驱动启动」与「下次启动移除 N 卡驱动」两个工具项），便于更新系统或排障。

### 使用方法

1. 克隆或下载本仓库中的 `EFI` 文件夹。
2. 使用 **OCAuxiliaryTools** 或 **ProperTree** 打开 `EFI/OC/config.plist`，在 `PlatformInfo -> Generic` 中填入你新生成的 `MacPro7,1` 三码：
   - `SystemSerialNumber`
   - `MLB`
   - `SystemUUID`
   - `ROM`（6 字节十六进制 MAC 地址）
3. 挂载目标磁盘的 EFI 分区（ESP），将 `EFI/BOOT` 与 `EFI/OC` 复制到 EFI 分区的 `EFI` 目录下。
4. 在 BIOS 中确认关闭 Secure Boot（安全启动），按需在 OpenCore 引导菜单执行一次 **Reset NVRAM** 后引导 macOS。
5. （可选）安装 NullMoth NVIDIA 驱动与 [ThinkBookControl](https://github.com/Haakka/ThinkBookControl)。

---

## English

### Hardware Specifications

| Component | Hardware | Notes / Drivers |
| :--- | :--- | :--- |
| **Model** | Lenovo ThinkBook 16p Gen 6 ADR (`21U1`) | BIOS `SKCN15WW` |
| **CPU** | AMD Ryzen 9 9955HX (16C/32T, Zen 5) | AMD Vanilla patches + `AMDRyzenCPUPowerManagement` + `SMCAMDProcessor` + `ForgedInvariant` |
| **Memory** | 48 GB DDR5 | Working |
| **dGPU** | NVIDIA GeForce RTX 5060 Laptop GPU (8 GB, `10DE:2D59`) | Metal 3 via NullMoth driver (installed separately in macOS); 240Hz HiDPI + external monitor |
| **iGPU** | AMD Radeon Graphics (`1002:13C0`) | Disabled via `DeviceProperties` (`disable-gpu`) |
| **Display** | 16" `MNG007DA6-2` (3840×2400, 1920×1200 HiDPI @ 240Hz) | `nvfbhidpi=1` + `BrightnessKeys.kext` |
| **Audio** | Realtek ALC287 (`10EC:0287`) | `AppleALC.kext` (`layout-id = 18`) + `SimpleHDA.kext` (macOS 26 Tahoe ready) |
| **Wi-Fi** | MediaTek MT7925 (Wi-Fi 7) | `WTLWireless.kext` v0.15.5 + `WTLWirelessNativeSequoia.kext` (native macOS Wi-Fi) |
| **Bluetooth** | MediaTek MT7925 Bluetooth (`0489:E111`) | `BlueToolFixup.kext` + `WTLWirelessBt.kext` + `LegionBtFix.kext` (Tahoe) |
| **Storage** | Dual NVMe SSDs (KIOXIA EXCERIA PRO / PLUS G3 2TB) | `NVMeFix.kext` |
| **Input** | PS/2 Keyboard + I2C HID Trackpad | `VoodooPS2Controller` (keyboard only) + `VoodooI2C` + `VoodooI2CHID` (`-vi2c-force-polling`) |
| **USB / Camera** | AMD XHCI + AzureWave Camera (`13D3:54BF`) | `USBToolBox.kext` + `UTBDefault.kext` (custom `UTBMap.kext` included but disabled by default) |
| **Battery / Thermal** | Battery reporting + Lenovo WMI EC fan bridge | `SMCBatteryManager.kext` + `ThinkBookFan.kext` (pairs with [ThinkBookControl](https://github.com/Haakka/ThinkBookControl)) |

### Quick Start

1. Download or clone this repository.
2. Open `EFI/OC/config.plist` and generate your own **`MacPro7,1`** SMBIOS values (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) using **GenSMBIOS** or **OCAuxiliaryTools**.
3. Copy `EFI/BOOT` and `EFI/OC` to your EFI System Partition (ESP).
4. Disable Secure Boot in BIOS, boot into OpenCore, run **Reset NVRAM** if switching from another EFI, and boot macOS.
5. Note on `WTLWirelessNativeSequoia.kext`: the native Wi-Fi plugin is ABI-pinned to macOS **15.8.3 (`24H241`, Darwin `24.6.0`)**. If you run a different macOS build, update the matching `WTLWireless` plugin accordingly.

---

## Included Components / 内置驱动与模块清单

### UEFI Drivers (`EFI/OC/Drivers`)

| Driver | Status | Purpose |
| :--- | :--- | :--- |
| `MmioSplitFix.efi` | Enabled (`LoadEarly`) | Splits 21U1 1 GB `0xC0000000` MMIO region so `0xFD000000-0xFFFFFFFF` (48 MB) stays whitelisted |
| `OpenRuntime.efi` | Enabled | OpenCore runtime services & memory quirk support |
| `OpenCanopy.efi` | Enabled | Graphical boot picker (`Acidanthera\GoldenGate` theme) |
| `HfsPlus.efi` | Enabled | HFS+ volume support |
| `ResetNvramEntry.efi` | Enabled | NVRAM reset entry in boot picker |

### ACPI Tables (`EFI/OC/ACPI`)

- `SSDT-EC.aml` — Fake Embedded Controller for macOS
- `SSDT-PLUG-ALT.aml` — CPU processor object definitions
- `SSDT-HPET.aml` — HPET / IRQ conflict fix
- `SSDT-XOSI.aml` — `_OSI` to `XOSI` spoof
- `SSDT-USB-Reset.aml` & `SSDT-USBX.aml` — USB controller reset & power properties
- `SSDT-ALIBFix.aml` — Returns `Zero` for firmware `ALIB` in macOS (21U1 `SKCN15WW`)
- `SSDT-FixShutdown.aml` — Clears `XHC0`/`XHC1`/`XHC2` PME before S5 shutdown to prevent reboot/hang

### Kexts (`EFI/OC/Kexts`)

| Kext | Version | Status | Purpose |
| :--- | :--- | :--- | :--- |
| `Lilu.kext` | `1.7.3` | Enabled | Core kext patching framework |
| `VirtualSMC.kext` | `1.3.9` | Enabled | SMC emulation |
| `SMCBatteryManager.kext` | `1.3.9` | Enabled | Laptop battery telemetry |
| `AMDRyzenCPUPowerManagement.kext` | `3.46.0` | Enabled | AMD Zen 5 CPU telemetry & power management |
| `SMCAMDProcessor.kext` | `3.46.0` | Enabled | VirtualSMC plugin for AMD CPU sensors |
| `ForgedInvariant.kext` | `1.5.0` | Enabled | TSC synchronization for AMD CPUs |
| `AppleMCEReporterDisabler.kext` | `1.2` | Enabled | Disables AppleIntelMCEReporter on AMD |
| `RestrictEvents.kext` | `1.1.7` | Enabled | CPU name (`AMD Ryzen 9 9955HX`) & `sbvmm` patches |
| `AMFIPass.kext` | `1.4.1` | Enabled | AMFI compatibility |
| `NMTrust.kext` | `1.0.0` | Enabled (`25.x`) | NullMoth code-signing trust helper (macOS 26 Tahoe) |
| `AppleALC.kext` | `1.9.9` | Enabled | Realtek ALC287 audio (`layout-id = 18`) |
| `SimpleHDA.kext` | `1.0.1` | Enabled (`25.x`) | Restores AppleHDA on macOS 26 Tahoe |
| `BrightnessKeys.kext` | `1.0.4` | Enabled | Native brightness hotkey support |
| `NVMeFix.kext` | `1.1.4` | Enabled | NVMe power management & compatibility |
| `USBToolBox.kext` + `UTBDefault.kext` | `1.2.0` / `1.0` | Enabled | USB port mapping |
| `VoodooI2C.kext` + `VoodooI2CHID.kext` | `2.9.1` / `1.0` | Enabled | I2C HID trackpad |
| `VoodooPS2Controller.kext` | `2.3.8` | Enabled | Built-in keyboard (`VoodooPS2Keyboard` only) |
| `WTLWireless.kext` (+ Native & Bt plugins) | `0.15.5` | Enabled | MediaTek MT7925 Wi-Fi 7 & Bluetooth |
| `BlueToolFixup.kext` | `2.7.2` | Enabled | Bluetooth stack fixup |
| `LegionBtFix.kext` | `0.3.0` | Enabled (`25.x`) | Bluetooth LE fix for macOS 26 Tahoe |
| `ThinkBookFan.kext` | `2.0.0` | Enabled | Lenovo ThinkBook 16p Gen 6 WMI EC fan & thermal bridge |
| `UTBMap.kext` | `1.1` | Disabled | Optional custom ThinkBook 16p G6 ADR USB map |
| `SMCLightSensor.kext` / `Sinetek-rtsx.kext` / `WhateverGreen.kext` / `YogaSMC.kext` | — | Disabled | Retained for optional testing / reference |

---

## Credits & License / 致谢与许可

- [Acidanthera](https://github.com/acidanthera) — OpenCore, Lilu, VirtualSMC, AppleALC, BrcmPatchRAM, VoodooPS2, NVMeFix, RestrictEvents, BrightnessKeys
- [AMD-OSX](https://github.com/AMD-OSX/AMD_Vanilla) — AMD Vanilla macOS kernel patches
- [ChefKissInc](https://github.com/ChefKissInc) — ForgedInvariant
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) — I2C HID trackpad driver
- [USBToolBox](https://github.com/USBToolBox/kext) — USB mapping kexts
- [trulyspinach](https://github.com/trulyspinach/SMCAMDProcessor) — AMDRyzenCPUPowerManagement & SMCAMDProcessor
- **WTLWireless** & **NullMoth** contributors — MediaTek MT7925 Wi-Fi/BT and NVIDIA GPU macOS enablement

The configuration files and documentation in this repository are released under the [MIT License](LICENSE). All included third-party binaries, drivers, and kexts remain subject to their respective upstream licenses.

> **Disclaimer / 免责声明**：本 EFI 仅供学习与技术交流，刷写或替换 EFI 前请做好备份，使用本配置造成的任何数据丢失或硬件问题由使用者自行承担。
