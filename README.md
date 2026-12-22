<div align="center">

<img src="banner.png" alt="BrotherEye: Nothing boots unseen. Bootloop protector for Magisk and KernelSU" width="100%">

<br>

[**Download**](https://github.com/TheBlackWereWolf/BrotherEye/releases/latest)&nbsp;&nbsp;•&nbsp;&nbsp;[**Changelog**](CHANGELOG.md)&nbsp;&nbsp;•&nbsp;&nbsp;[**Report a bug**](https://github.com/TheBlackWereWolf/BrotherEye/issues)&nbsp;&nbsp;•&nbsp;&nbsp;[**Telegram**](https://t.me/TheBlackWereWolf)

</div>

## How it works

When your phone keeps failing to boot, BrotherEye escalates one stage at a time, only as far as it needs to.

| Stage | When | What gets disabled |
|:---:|---|---|
| **1** | Bootloop detected | Modules that are **new or changed** since the last good boot |
| **2** | Still looping | All non-whitelisted modules |
| **3** | Still looping | **Everything**, including whitelisted modules and BrotherEye itself |

> [!NOTE]
> If BrotherEye can't tell what changed, it skips straight to stage 2.

## Features

| Feature | What it does |
|---|---|
| **Targeted disable** | Goes after recent changes first |
| **Adjustable trigger** | Acts after 1–4 failed boots, with a boot timeout |
| **Whitelist** | Spares chosen modules until the last resort |
| **Framework watch** | Keeps watching for a short period after boot |
| **Script monitoring** | Optional, for `service.d` and `post-mount.d` |
| **Daemon checks** | Optional, for `vold` and `servicemanager` |
| **WebUI + Action menu** | Change settings from your root manager |

## Install

**Requires** Magisk or KernelSU on arm64 or x86_64.

1. Download `BrotherEye_v1_1.zip` from [Releases](https://github.com/TheBlackWereWolf/BrotherEye/releases). Skip the "Source code" files.
2. Flash it from the **Modules** tab of your root manager.
3. Pick your options with the volume keys, then reboot.

> [!WARNING]
> No bootloop protector catches everything. Scripts in `post-fs-data.d` and `post-mount.d` run too early to be caught automatically. Keep backups and a working recovery.

## License

[GPL-3.0](LICENSE). The bundled `jq` tool is covered in [third-party notices](THIRD_PARTY_NOTICES.txt).

<br>

<div align="center">
<sub>Made by <a href="https://github.com/TheBlackWereWolf">TheBlackWereWolf</a></sub>
</div>
