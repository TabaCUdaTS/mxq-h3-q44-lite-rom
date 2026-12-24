# MXQ H3 Q44 Lite ROM

[Português](README.md)

Experimental community firmware modification for an old 1 GB RAM TV box. Not an official MXQ, Allwinner or Google release.

**Version 1.0 (internal R5-RAW)** was physically tested on December 23, 2026, by [TabaCUdaTS](https://github.com/TabaCUdaTS). PhoenixCard Product mode completed with CARD OK, and the box subsequently booted without the SD card. Wi-Fi, remote control, SmartTube and the user's IPTV application worked. The tester reported a smoother interface; no controlled performance benchmark was performed on this particular unit.

## Tested hardware

- MXQ Pro BR 4K 5G, PCB Q44_V4.1_20210120.
- Allwinner H3 (sun8iW7), quad-core Cortex-A7, 32-bit ARMv7, 1 GB RAM.
- NAND storage, capacity not independently confirmed (4/8 GB readings differ).
- SSV6XXX_SDIO Wi-Fi; base firmware labeled SV6256-XR819.
- Android 7.0 / API 24, kernel 4.4.55, dolphin_fvd_p1 / exdroid.

Do not assume compatibility based on the MXQ brand name. Board revisions and wireless chipsets vary.

## Changes and limitations

The V8.1 base was repacked with a RAW ext4 system payload inside the Allwinner IMAGEWTY container. The R5 package documents selective app removal, TV Detox launcher, NAND I/O tuning, low-RAM settings, and changes to the preinstall script to prevent launching qw as a daemon and installing APKs from arbitrary directories. The original kernel, drivers and other payloads were retained according to the original build notes.

Bluetooth remains unresolved. Official YouTube was omitted after failed tests. SmartTube and IPTV are installed separately. Google Play components were retained from the base, but certification and updates are unverified. SuperSU and qw remain; this is not a root-free or security-audited ROM. Vendor OTA was removed.

## Installation and safety

Use the exact matching firmware and verify its SHA-256 digest before writing. PhoenixCard 4.2.7 **Start up** is for testing; **Product** writes internal storage and can erase data or render incompatible hardware unbootable. Do not interrupt flashing. Wait for CARD OK, power off, remove the card, then boot again. Cancel Windows format prompts after burning the card. Keep matching original firmware available for recovery; recovery is not guaranteed on every device.

Android 7 is obsolete. Do not use the box for sensitive data; avoid your primary Google account and consider a guest network. See [Google device certification guidance](https://support.google.com/googleplay/answer/7165974).

This repository documents the changes, test history and checksums. Public binary distribution requires confirmation of applicable third-party permissions; it is not implied that the entire vendor firmware is open source. Obtain SmartTube independently at its [upstream repository](https://github.com/yuliskov/SmartTube).

See the [technical notes](docs/TECNICO.md), [installation guide](docs/INSTALACAO.md), and [checksums](SHA256SUMS.txt). Credits and research references are listed in the Portuguese README.
