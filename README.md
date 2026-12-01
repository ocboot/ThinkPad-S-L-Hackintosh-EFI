# ThinkPad S L — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-10-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ThinkPad S L** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ThinkPad L14 Gen 1** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-S-L-Hackintosh-EFI/releases/download/latest/ThinkPad-L14-Gen-1-EFI.7z) · [Details](https://ocboot.com/thinkpad-l14-gen-1-efi/) |
| **ThinkPad L460** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-S-L-Hackintosh-EFI/releases/download/latest/ThinkPad-L460-EFI.7z) · [Details](https://ocboot.com/thinkpad-l460-efi/) |
| **ThinkPad L490** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-S-L-Hackintosh-EFI/releases/download/latest/ThinkPad-L490-EFI.7z) · [Details](https://ocboot.com/thinkpad-l490-efi/) |
| **ThinkPad L590** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-S-L-Hackintosh-EFI/releases/download/latest/ThinkPad-L590-EFI.7z) · [Details](https://ocboot.com/thinkpad-l590-efi/) |
| **ThinkPad S1 Yoga 12** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-S-L-Hackintosh-EFI/releases/download/latest/ThinkPad-S1-Yoga-12-EFI.7z) · [Details](https://ocboot.com/thinkpad-s1-yoga-12-efi/) |
| **ThinkPad S2 2nd Gen** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-S-L-Hackintosh-EFI/releases/download/latest/ThinkPad-S2-2nd-Gen-EFI.7z) · [Details](https://ocboot.com/thinkpad-s2-2nd-gen-efi/) |
| **ThinkPad S2 3rd Gen - L380 - L380 Yoga** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-S-L-Hackintosh-EFI/releases/download/latest/ThinkPad-S2-3rd-Gen-L380-L380-Yoga-EFI.7z) · [Details](https://ocboot.com/thinkpad-s2-3rd-gen-l380-yoga-efi/) |
| **ThinkPad S2 4th Gen - L390** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-S-L-Hackintosh-EFI/releases/download/latest/ThinkPad-S2-4th-Gen-L390-EFI.7z) · [Details](https://ocboot.com/thinkpad-s2-4th-gen-l390-efi/) |
| **ThinkPad S2 5th Gen - L13 - L13 Yoga** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-S-L-Hackintosh-EFI/releases/download/latest/ThinkPad-S2-5th-Gen-L13-L13-Yoga-EFI.7z) · [Details](https://ocboot.com/thinkpad-s2-5th-gen-l13-yoga-efi/) |
| **ThinkPad S5** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-S-L-Hackintosh-EFI/releases/download/latest/ThinkPad-S5-EFI.7z) · [Details](https://ocboot.com/thinkpad-s5-efi/) |

## Model Notes & BIOS Settings

### ThinkPad L14 Gen 1

ThinkPad L14 Gen 1 (i7-10510U + AMD Radeon 625, 10th Gen Comet Lake-U) Hackintosh running Monterey 12.1. iGPU, audio, Ethernet, Wi-Fi, Bluetooth, battery indicator, trackpad, HiDPI, and HDMI external display all work—roughly 90% complete.

BIOS settings: Disable Secure Boot and disable Security Chip under Security.

### ThinkPad L490

ThinkPad L490 (i3-8145U, 8th Gen Whiskey Lake) Hackintosh running Monterey 12.1. iGPU, audio, USB, Ethernet, Wi-Fi, Bluetooth, battery, trackpad, and webcam all work properly.

### ThinkPad S1 Yoga 12

If the screen shows artifacts/garbled graphics on boot, close the lid and reopen it, then set the display resolution to 1600x900.

### ThinkPad S2 2nd Gen

ThinkPad S2 2nd Gen (i5-7200U) Hackintosh, supports Ventura 13.7.5 (can also install Sonoma 14, though Ventura 13 is recommended).

Known Issues: Touchscreen does not work; trackpad is mostly usable; HDMI external display output works, but requires a reboot to detect.

Compatible models: ThinkPad 13 Gen 2.

### ThinkPad S2 3rd Gen - L380 - L380 Yoga

ThinkPad L380 Yoga (i7-8550U, 2K display) Hackintosh running Monterey 12.6.1; should theoretically support Ventura and newer (untested, test at your own discretion).

ThinkPad S2 3rd Gen (i5-8250U) Hackintosh running Monterey 12.6.5. iGPU, audio, USB, Ethernet, Wi-Fi, Bluetooth, battery, and trackpad are all working.

ThinkPad L380 Yoga (i5-8250U, 8th Gen Kaby Lake-R) single-boot Hackintosh, installed via vanilla USB with Monterey 12.5. iGPU, audio, Ethernet, Wi-Fi, Bluetooth, battery, trackpad, CPU power management, and card reader all work smoothly.

Universal compatibility: ThinkPad L380 (Types: 20M5, 20M6), ThinkPad L380 Yoga (Types: 20M7, 20M8), ThinkPad S2 3rd Gen (Types: 20M7, 20M8).

### ThinkPad S2 4th Gen - L390

ThinkPad L390 Hackintosh builds: i5-8265U on Monterey 12.6.4, and i3-8145U on Sonoma 14.5 (updated 2024-06-05).

Notes:
1. The 1366x768 panel has rather low resolution.
2. Wi-Fi can be slow to connect under Ventura—after rebooting, scanning for networks may take a while, so wait patiently.

Compatible models: ThinkPad S2 4th Gen.

### ThinkPad S2 5th Gen - L13 - L13 Yoga

ThinkPad S2 5th Gen (i5-10210U, 10th Gen Comet Lake-U) Hackintosh running Ventura 13.3. Mostly working well, except the trackpad can be intermittent (sometimes works, sometimes freezes).

ThinkPad L13 (i7-10510U, 10th Gen Comet Lake-U) Hackintosh running Monterey 12.3.1. iGPU, audio, Ethernet, Wi-Fi, Bluetooth, trackpad, webcam, and battery all work properly. Note: External display does not work.

ThinkPad S2 5th Gen (i7-10510U, 10th Gen Comet Lake-U) Hackintosh running Big Sur 11.2. Nearly everything works out of the box.

Compatible models: ThinkPad L13 (Types: 20R3, 20R4), ThinkPad L13 Yoga (Types: 20R5, 20R6), ThinkPad S2 5th Gen (Types: 20R7, 20R8).
Specs: i7-10510U / 16GB / KXG6AZNV512G TOSHIBA NVMe SSD / 1080p / ALC285 / Intel AX201 / Intel Ethernet.

BIOS: Generally just disable Secure Boot. Updating to the latest BIOS version is strongly recommended.
Sequoia 15 may hang during reboot and fail to boot; Sonoma 14 is recommended.

### ThinkPad S5

ThinkPad S5 (6th Gen Skylake-H platform, i5-6300HQ) Hackintosh. The same package contains two EFIs: one for Big Sur 11.6.5 and one for Monterey 12.7.2.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ThinkPad-S-L-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
