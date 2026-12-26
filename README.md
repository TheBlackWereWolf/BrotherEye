<div align="center">

<img src="banner.png" alt="BrotherEye: Nothing boots unseen" width="100%">

<a href="https://github.com/TheBlackWereWolf/BrotherEye/releases/latest"><img alt="Download the latest release" src="https://img.shields.io/github/v/release/TheBlackWereWolf/BrotherEye?style=for-the-badge&label=Download&color=c62828&logo=github&logoColor=white"></a>
<a href="https://github.com/TheBlackWereWolf/BrotherEye/releases"><img alt="Total downloads and release notes" src="https://img.shields.io/github/downloads/TheBlackWereWolf/BrotherEye/total?style=for-the-badge&label=Downloads&color=2e7d32"></a>
<a href="https://github.com/TheBlackWereWolf/BrotherEye/issues"><img alt="Report a bug" src="https://img.shields.io/github/issues/TheBlackWereWolf/BrotherEye?style=for-the-badge&label=Report%20a%20bug&color=ef6c00"></a>
<a href="https://t.me/TheBlackWereWolf"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-Chat-229ED9?style=for-the-badge&logo=telegram&logoColor=white"></a>

</div>

## How it works

When your phone keeps failing to boot, BrotherEye escalates one stage at a time, only as far as it needs to.

| Stage | When | What gets disabled |
|:---:|:---:|---|
| 1 | Bootloop detected | Modules that are **new or changed** since the last good boot |
| 2 | Still looping | All non-whitelisted modules |
| 3 | Still looping | **Everything**, including whitelisted modules and BrotherEye itself |

> [!NOTE]
> If BrotherEye can't tell what changed, it skips straight to stage 2.

## Features

| Feature | What it does |
|---|---|
| **Targeted disable** | Goes after recent changes first |
| **Adjustable trigger** | Acts after 1–4 failed boots, with a boot timeout |
| **Whitelist** | Spares chosen modules until the last resort |
| **Framework watch** | Keeps watching for a short period after boot |
| **Script monitoring** | Optional, for `service.d`, `post-mount.d` and `post-fs-data.d` |
| **Daemon checks** | Optional, for `vold` and `servicemanager` |
| **WebUI + Action menu** | Change settings from your root manager |

## Install

**Requires** Magisk or KernelSU on arm64 or x86_64.

1. Download `BrotherEye_v1_6.zip` from [Releases](https://github.com/TheBlackWereWolf/BrotherEye/releases). Skip the "Source code" files.
2. Flash it from the **Modules** tab of your root manager.
3. Pick your options with the volume keys, then reboot.

> [!WARNING]
> No bootloop protector catches everything. Scripts in `post-fs-data.d` run before BrotherEye does, so one that hangs the phone there won't be caught. Keep backups and a working recovery.

## License

[GPL-3.0](LICENSE). The bundled `jq` tool is covered in [third-party notices](THIRD_PARTY_NOTICES.txt).

<div align="center">

<sub>Made by <a href="https://github.com/TheBlackWereWolf">TheBlackWereWolf</a></sub>

</div>
