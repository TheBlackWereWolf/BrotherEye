# BrotherEye

**Nothing boots unseen.**   To put it simply; it is a smart bootloop protector for Magisk and KernelSU. If a module sends your phone into a bootloop, BrotherEye finds it and shuts it off, by targeting only the problematic module instead of caressing every module at hand.

## Features

- Disables culprit modules, with an option to also reboot to recovery
- Adjustable trigger threshold (1–4 failed boots) and boot timeout
- Watches the Android framework for a short period after boot
- Optional monitoring of `service.d` scripts and of the `vold` and `servicemanager` daemons
- Whitelist for modules that must never be disabled
- WebUI and action menu for settings
- Optional backup of some critical partitions during install

## Requirements

An arm64 device rooted with Magisk or KernelSU.

## Install

1. Download `BrotherEye_v1_0.zip` from [Releases](https://github.com/TheBlackWereWolf/BrotherEye/releases). Don't use the "Source code" downloads.
2. Flash it in your root manager's Modules tab.
3. Choose your options with the volume keys, then reboot.

## Warning

No bootloop protector catches everything. Scripts in `post-fs-data.d` and `post-mount.d` run too early to be caught automatically. Keep your own backups and a working recovery.

The install-time backup may contain your IMEI and calibration data. Never share it.

## License

GPL-3.0. See `LICENSE`. Bundled tools are listed in `THIRD_PARTY_NOTICES.txt`.

Telegram: [@TheBlackWereWolf](https://t.me/TheBlackWereWolf)
