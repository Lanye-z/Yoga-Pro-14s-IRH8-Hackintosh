# Yoga Pro 14s IRH8 Hackintosh

联想 Yoga Pro 14s IRH8（82Y7）的 OpenCore EFI，面向 Intel Core i9-13900H / Iris Xe Graphics（8086:A7A0），基于定制 WhateverXe 0.8.3 适配 macOS Tahoe（26）。

> 本项目仍处于持续适配阶段。以下为维护者在本机的阶段性实测结果，不代表所有同型号或不同硬件配置均可直接使用。

## 1. 目前实现的功能

| 功能 | 状态 | 说明 |
| --- | --- | --- |
| macOS 启动 | ✅ 已实现 | OpenCore 引导 macOS Tahoe |
| Iris Xe 核显 / Metal | ✅ 已实测 | 8086:A7A0，采用定制 WhateverXe |
| 内置屏幕 | ✅ 已实测 | 3072 × 1920，已实现 120 Hz，长期稳定性仍需验证 |
| 机身 HDMI | ✅ 已实测 | 3840 × 2160 @ 60 Hz，已修复测试显示器的伪色问题 |
| USB-C 扩展坞视频输出 | ✅ 已实测 | HP Thunderbolt Dock G4，测试中实现 1080p 输出；不等同于完整雷电支持 |
| 三屏独立显示 | ✅ 已实测 | 内屏 + HDMI 4K60 + 扩展坞 1080p |
| 键盘及触控板 | 🟡 部分确认 | 已配置 VoodooPS2 / VoodooI2C，触控板实测可用；全部按键和手势待核验 |
| USB、蓝牙、摄像头 | 🟡 部分可用 | 存在间歇性控制器故障，详见已知问题 |
| Wi-Fi、音频、电池及亮度相关功能 | 🟡 已配置 | 包含相应驱动和补丁；本说明暂不将所有功能标记为完整实测通过 |

### 适用硬件及主要组件

| 项目 | 配置 |
| --- | --- |
| 机型 | Lenovo Yoga Pro 14s IRH8（82Y7） |
| CPU | Intel Core i9-13900H |
| iGPU | Intel Iris Xe Graphics，PCI ID 8086:A7A0 |
| 内屏 | 3072 × 1920，最高 120 Hz |
| macOS | Tahoe（26） |
| SMBIOS | MacBookPro16,2 |
| WhateverXe | 0.8.3（定制构建） |
| Lilu / VirtualSMC | 1.7.3 / 1.3.9 |
| AirportItlwm | 2.4.0 |
| ThunderboltA73EProbe | 0.1.0（实验性） |

当前 EFI 包含针对内屏高刷、HDMI 2.0、RGB8、多屏输出及唤醒的定制适配。不要直接以未经测试的上游版本替换 WhateverXe。

## 2. 如何使用 EFI

1. 核对机型、CPU、核显设备 ID、屏幕、无线网卡及 USB 拓扑。其他硬件版本可能需要调整 ACPI、DeviceProperties 或 USBMap。
2. 备份原 EFI，准备 FAT32 格式的 U 盘 EFI 系统分区（ESP），将本项目的 `EFI` 目录复制到该分区根目录。确保路径为 `EFI/BOOT/BOOTx64.efi` 和 `EFI/OC/config.plist`。
3. 使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 为 `MacBookPro16,2` 生成自己的机器身份信息，用 [ProperTree](https://github.com/corpnewt/ProperTree) 编辑 `EFI/OC/config.plist` 中的 `PlatformInfo → Generic`：

   | 字段 | 设置 |
   | --- | --- |
   | SystemProductName | 保留 MacBookPro16,2 |
   | SystemSerialNumber | 填写自行生成的序列号 |
   | MLB | 填写自行生成的主板序列号 |
   | SystemUUID | 填写自行生成的 UUID |
   | ROM | 填写本机唯一的 6 字节 ROM 值（Data 类型） |

   **公开 EFI 已清除个人机器身份信息。不要使用空白或全零占位值登录 Apple 账户，也不要公开自己生成的身份信息。**
4. 根据实际 BIOS 版本核对 UEFI 引导、Secure Boot 等设置。本项目暂不提供未经核验的统一 BIOS 参数表。使用与 EFI 中 OpenCore 相同版本的 `ocvalidate` 检查配置。
5. 优先通过 U 盘启动测试，确认系统、显示、输入设备、网络和 USB 工作情况；确认后再替换硬盘上的 EFI。保留可恢复的原 EFI。
6. 如需安装 macOS，可参考 [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)。本项目不包含 macOS 安装镜像。

注意：此配置包含实验性驱动及兼容性补丁，OpenCore 的 SecureBootModel 当前为 Disabled。不要将其视为原生 Mac 的安全配置；不要盲目升级 macOS、OpenCore 或驱动。

## 3. 已知问题及后续计划

- **USB 控制器间歇性失效（8086:51ED）**：故障时曾出现内置蓝牙、摄像头及机身 USB-A 无法使用，而扩展坞有线网卡和部分 USB 存储设备仍正常。根因仍待确认。
- **雷电 / USB4**：扩展坞部分功能可用，但不代表完整雷电驱动。曾出现连接雷电扩展坞启动时反复重启的现象；控制器初始化、热插拔与启动稳定性仍需完善。
- **HDMI 唤醒及盒盖切换**：存在熄屏后首次唤醒异常，以及盒盖多屏切换时 4K60 自动降至 4K30 后黑屏的情况；切回 60 Hz 曾恢复正常。
- **睡眠与唤醒**：多屏、扩展坞和盒盖组合场景尚未完全稳定。
- **内屏 120 Hz**：已实现实机输出，但仍需验证不同启动及唤醒场景下的稳定性。
- **隔空投送等 Apple 生态功能**：暂不标记为完整支持。
- 其余硬件功能以及其他 macOS 版本的兼容性仍需进一步测试。

欢迎通过 [Issues](https://github.com/Lanye-z/Yoga-Pro-14s-IRH8-Hackintosh/issues) 反馈问题。请附机型、BIOS / macOS 版本、问题复现步骤及脱敏日志，不要提交个人 SMBIOS、MAC 地址或 Wi-Fi 密码。

## 致谢

感谢 [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)、[WhateverXe](https://github.com/b00t0x/WhateverXe)、[Lilu](https://github.com/acidanthera/Lilu)、[VirtualSMC](https://github.com/acidanthera/VirtualSMC)、[AppleALC](https://github.com/acidanthera/AppleALC)、[itlwm](https://github.com/OpenIntelWireless/itlwm)、[IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware)、[VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)、[YogaSMC](https://github.com/zhen-zen/YogaSMC) 及其他第三方项目的开发者。

第三方组件的版权和许可证归各自作者所有；本仓库的 EFI 配置不改变这些组件的原有授权。定制驱动的源码、补丁出处和完整许可证清单仍需补充。

本项目仅用于个人研究与技术交流，不保证适用于其他设备或未来系统版本。
