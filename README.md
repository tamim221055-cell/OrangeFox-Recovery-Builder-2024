# 🦊 OrangeFox R12 for Infinix Hot 30 (X6831)

Unofficial OrangeFox Recovery build.

| Item | Detail |
|---|---|
| Version | R12.0_1 |
| Chipset | MT6768 (Helio G88) |
| Partition | boot (A/B) |
| Tested on | Android 13 (250218V2850) |

## Download
[Releases](https://github.com/tamim221055-cell/OrangeFox-Recovery-Builder-2024/releases)

## Install
Unlocked bootloader required. Back up stock boot.img first.

    fastboot flash boot OrangeFox-R12-X6831-fixed.img
    fastboot reboot recovery

## Status
- Working: boot, data decryption, system boot
- Issue: MTP USB driver error
- Untested: OTG, sideload, backup/restore

## Credits
- OrangeFox Team
- [Sorcerer-0](https://github.com/Sorcerer-0/device_infinix_X6831): device tree
- [kinguser981](https://github.com/kinguser981/OrangeFox-Recovery-Builder-2024): builder

## Disclaimer
Flash at your own risk.
