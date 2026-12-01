# HP OMEN AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP OMEN AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP OMEN 15-en0xxx Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-OMEN-AMD-Hackintosh-EFI/releases/download/latest/HP-OMEN-15-en0xxx-Ryzen-EFI.7z) · [Details](https://ocboot.com/hp-omen-laptop-15-en0xxx-efi/) |

## Model Notes & BIOS Settings

### HP OMEN 15-en0xxx Ryzen

Disable Secure Boot in BIOS.

If the stock SSD is a PM981, macOS cannot be installed on it; add another SSD or replace the stock SSD.

iGPU does not support hardware acceleration.

Tested BIOS version is F.16; if you cannot boot into macOS, try flashing this BIOS version. Please disable Secure Boot in BIOS.

Battery percentage display works.

HP OMEN 15 (2020 AMD Ryzen Edition).

Microphone works (requires installing AMDMicrophone).

Trackpad works.

Bluetooth works.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-OMEN-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
