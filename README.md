<div align="center">

<img src="banner.png" alt="BrotherEye" width="300">

# BrotherEye

### 👁 Nothing boots unseen.

A smart bootloop protector for **Magisk** and **KernelSU**

[![Release](https://img.shields.io/github/v/release/TheBlackWereWolf/BrotherEye?style=for-the-badge&color=c62828)](https://github.com/TheBlackWereWolf/BrotherEye/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/TheBlackWereWolf/BrotherEye/total?style=for-the-badge&color=2e7d32)](https://github.com/TheBlackWereWolf/BrotherEye/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-1565c0?style=for-the-badge)](LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-contact-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/TheBlackWereWolf)

**[⬇ Download](https://github.com/TheBlackWereWolf/BrotherEye/releases/latest)** · [Changelog](CHANGELOG.md) · [Report a bug](https://github.com/TheBlackWereWolf/BrotherEye/issues)

</div>

---

## 🧠 How it works

If your phone keeps failing to boot, BrotherEye first disables only the modules that are **new or changed** since the last good boot. It goes further only if that isn't enough.

```mermaid
flowchart LR
    A[🔁 Bootloop] --> B[🎯 Disable new or changed modules]
    B -- still looping --> C[🔒 Disable all non-whitelisted]
    C -- still looping --> D[☢️ Disable every module]
```

> [!NOTE]
> If it can't tell what changed, it skips straight to disabling all non-whitelisted modules. The last stage disables **everything**, including whitelisted modules and BrotherEye itself.

## ✨ Features

| | |
|---|---|
| 🎯 **Targeted disable** | Goes after recent changes first |
| 🎚 **Adjustable** | Trigger after 1–4 failed boots, with a boot timeout |
| 🛡 **Whitelist** | Spares chosen modules until the last resort |
| 👀 **Framework watch** | Keeps watching for a short period after boot |
| 📜 **Script monitoring** | Optional, for `service.d` and `post-mount.d` |
| ⚙️ **Daemon checks** | Optional, for `vold` and `servicemanager` |
| 🌐 **WebUI + Action menu** | Change settings from your root manager |

## 📦 Install

1. Download `BrotherEye_v1_1.zip` from [Releases](https://github.com/TheBlackWereWolf/BrotherEye/releases). Skip the "Source code" files.
2. Flash it from the **Modules** tab of your root manager.
3. Pick your options with the volume keys, then reboot.

**Requires:** arm64 or x86_64, rooted with Magisk or KernelSU.

## ⚠️ Before you rely on it

No bootloop protector catches everything. Scripts in `post-fs-data.d` and `post-mount.d` run too early to be caught automatically. Keep backups and a working recovery.

## 📄 License

[GPL-3.0](LICENSE). The bundled `jq` tool is covered in [third-party notices](THIRD_PARTY_NOTICES.txt).

<div align="center">

Made by [TheBlackWereWolf](https://github.com/TheBlackWereWolf) 🐺

</div>
