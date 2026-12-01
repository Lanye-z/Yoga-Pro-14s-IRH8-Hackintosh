# Yoga Pro 14s IRH8 Hackintosh

**English** | [简体中文](README.md)

An OpenCore EFI for the Lenovo Yoga Pro 14s IRH8 (82Y7), equipped with an Intel Core i9-13900H and Intel Iris Xe Graphics (8086:A7A0), running macOS Tahoe 26.7.1 with a custom build of WhateverXe 0.8.3.

> This project is under active development. The following results reflect hardware testing on the maintainer's own machine and do not guarantee compatibility with every unit of the same model or other hardware configurations.

## 1. Working Features

| Feature | Status | Notes |
| --- | --- | --- |
| macOS boot | ✅ Working | Boots macOS Tahoe 26.7.1 through OpenCore |
| Iris Xe graphics / Metal | ✅ Tested | 8086:A7A0, using a custom WhateverXe build |
| Internal display | ✅ Tested | 3072 × 1920 at 120 Hz; long-term stability still needs verification |
| Built-in HDMI | ✅ Tested | 3840 × 2160 @ 60 Hz; incorrect colors have been fixed on the tested display |
| USB-C dock video output | ✅ Tested | 1080p output tested with an HP Thunderbolt Dock G4; USB-C video output only, Thunderbolt functionality is unavailable |
| Three independent displays | ✅ Tested | Internal display + HDMI 4K60 + dock 1080p |
| Keyboard and trackpad | ✅ Working | Both work normally; keyboard backlight must be enabled manually with Fn + Space |
| USB, Bluetooth and webcam | 🟡 Partially working | Intermittent controller failure; see known issues |
| Wi-Fi | ✅ Working | Wireless networking works normally |
| Audio output | ✅ Working | Microphone is unsupported due to the lack of a driver |
| Battery | ✅ Working | Battery-related functions work normally |
| Display brightness | ✅ Manual adjustment works | Automatic brightness adjustment is not supported |
| Thunderbolt / USB4 | ❌ Not working | Some low-level adaptation has been completed, but Thunderbolt functionality remains entirely unavailable |
| Sleep and wake | ❌ Not working | The system cannot wake from sleep |

### Supported Hardware and Main Components

| Item | Configuration |
| --- | --- |
| Model | Lenovo Yoga Pro 14s IRH8 (82Y7) |
| CPU | Intel Core i9-13900H |
| iGPU | Intel Iris Xe Graphics, PCI ID 8086:A7A0 |
| Internal display | 3072 × 1920, up to 120 Hz |
| Tested macOS version | Tahoe 26.7.1 |
| SMBIOS | MacBookPro16,2 |
| WhateverXe | 0.8.3 (custom build) |
| Lilu / VirtualSMC | 1.7.3 / 1.3.9 |
| AirportItlwm | 2.4.0 |
| ThunderboltA73EProbe | 0.1.0 (experimental) |

The current EFI includes custom adaptations for high refresh rates on the internal display, HDMI 2.0, RGB8, multi-display output and wake behavior. Do not replace WhateverXe with an untested upstream build.

## 2. How to Use the EFI

> **This EFI does not work fully out of the box.** Graphics support consists of WhateverXe.kext in the EFI and the WhateverXe Graphics component, which must be installed separately in macOS. Copying the EFI alone is not sufficient to enable full graphics acceleration.

1. Verify the laptop model, CPU, iGPU device ID, display, wireless adapter and USB topology. Different hardware configurations may require changes to ACPI, DeviceProperties or USBMap.
2. Back up your existing EFI. Prepare a FAT32-formatted EFI System Partition (ESP) on a USB drive, then copy the `EFI` directory from this repository to the root of that partition. Verify that the paths are `EFI/BOOT/BOOTx64.efi` and `EFI/OC/config.plist`.
3. Use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate your own machine identifiers for `MacBookPro16,2`, and edit `PlatformInfo → Generic` in `EFI/OC/config.plist` using [ProperTree](https://github.com/corpnewt/ProperTree):

   | Field | Configuration |
   | --- | --- |
   | SystemProductName | Keep MacBookPro16,2 |
   | SystemSerialNumber | Enter your own generated serial number |
   | MLB | Enter your own generated board serial number |
   | SystemUUID | Enter your own generated UUID |
   | ROM | Enter a unique 6-byte ROM value for your machine (Data type) |

   **Personal machine identifiers have been removed from the public EFI. Do not sign in to your Apple Account with blank or all-zero placeholders, and do not publish your own generated identifiers.**
4. Check UEFI boot, Secure Boot and other settings for your specific BIOS version. This project does not currently provide a universal, unverified BIOS settings table. Validate the configuration with `ocvalidate` from the matching OpenCore version.
5. Boot the target macOS installation from the USB drive first. For a fresh installation, refer to the [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/). This project does not include a macOS installation image.
6. Install WhateverXe Graphics:
   - Lilu, WhateverXe, AMFIAnchor and AMFIAnchorInjector are already included and enabled in this EFI. The required WhateverXe boot arguments and `csr-active-config=03080000` (`0x803`) are already configured; there is no need to add these components again.
   - Download the `WhateverXe-Graphics-*.pkg` installer compatible with this EFI's WhateverXe build and the target macOS version from [WhateverXe Graphics Releases](https://github.com/b00t0x/WhateverXe-Graphics/releases). Do not blindly install the latest version. This project currently uses a custom WhateverXe 0.8.3 build; the exact tested Graphics package version has yet to be documented.
   - Run the `.pkg` in the target macOS installation and restart after installation completes. If an older Xe system patch is present, restore it first according to the official instructions. Resolve any installation errors before restarting. The installer places components under `/Library` and rebuilds AuxKC without modifying the system volume or system snapshots. Keep AMFI enabled and do not load WhateverGreen and WhateverXe together.
   - See [WhateverXe Installation](https://github.com/b00t0x/WhateverXe#installation) and [WhateverXe Graphics Install](https://github.com/b00t0x/WhateverXe-Graphics#install) for detailed requirements and installation instructions.
7. After restarting, verify graphics acceleration, displays, input devices, networking and USB functionality before considering replacing the EFI on the internal drive. Keep your original EFI and a system recovery method available.

Note: This configuration includes experimental drivers and compatibility patches. OpenCore's SecureBootModel is currently set to Disabled. Do not treat it as equivalent to the security configuration of a genuine Mac, and do not blindly update macOS, OpenCore or drivers.

## 3. Known Issues and Future Plans

- **Intermittent USB controller failure (8086:51ED)**: During a failure, built-in Bluetooth, the webcam and built-in USB-A ports have stopped working, while the dock's Ethernet adapter and some USB storage devices remained functional. The root cause has not yet been confirmed.
- **Thunderbolt / USB4**: Thunderbolt functionality is currently completely unavailable. Some low-level fixes and adaptations have been made, but functional Thunderbolt support has not been achieved. USB-C video output through a dock does not imply working Thunderbolt support.
- **HDMI multi-display switching when closing the lid**: When closing the lid in a multi-display setup, the 4K60 Hz output may automatically switch to 4K30 Hz and go black. Switching back to 60 Hz has restored the display in testing.
- **Sleep and wake**: Sleep is not usable because the system cannot wake after entering sleep.
- **Microphone**: Not working due to the lack of a driver.
- **Automatic brightness adjustment**: Not supported; manual brightness adjustment works normally.
- **Keyboard backlight**: Must be enabled manually with Fn + Space.
- **Internal display at 120 Hz**: Verified on real hardware, but stability across different boot and wake scenarios still needs testing.
- **AirDrop and other Apple ecosystem features**: Not claimed to be fully supported.
- Other hardware features and compatibility with other macOS versions require further testing.


## Credits

Thanks to the developers of [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg), [WhateverXe](https://github.com/b00t0x/WhateverXe), [Lilu](https://github.com/acidanthera/Lilu), [VirtualSMC](https://github.com/acidanthera/VirtualSMC), [AppleALC](https://github.com/acidanthera/AppleALC), [itlwm](https://github.com/OpenIntelWireless/itlwm), [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware), [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C), [YogaSMC](https://github.com/zhen-zen/YogaSMC) and other third-party projects.

Third-party components remain subject to their respective authors' copyrights and licenses. The EFI configuration in this repository does not change those licenses. Source code for custom drivers, patch origins and a complete list of licenses still need to be documented.

This project is intended for personal research and technical discussion only. Compatibility with other devices or future macOS versions is not guaranteed.
