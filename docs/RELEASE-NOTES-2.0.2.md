# Repetier-Server 2.0.2

> [!IMPORTANT]
> **Repetier-Server 2.0.2 is free for everyone** – all features, for personal and commercial use,
> without a license key.
>
> **This is the final release.** Development has ended permanently. There will be no further
> releases of any kind, including no security updates and no bug fixes. Use Repetier-Server in
> private, local networks only and do not expose it to the internet. Please read the
> [end-of-life notice](https://github.com/repetier/Repetier-Server#end-of-life--please-read).

## What's new in 2.0.2

This is a bug-fix release. If you already use 2.0.0 or 2.0.1, you can install 2.0.2 over your
existing installation.

- Fixed the "save configuration" message showing up although the configuration was already saved.
- Fixed a slow server shutdown when webcam streams were open. go2rtc no longer keeps running
  after the server has stopped.

The full list of changes is in the
[changelog](https://github.com/repetier/Repetier-Server/blob/main/CHANGELOG.md).

## Download

| Platform                   | File                                      |
| -------------------------- | ----------------------------------------- |
| Windows (64-bit Intel/AMD) | `Repetier-Server-2.0.2-windows-x64.exe`   |
| Windows (ARM)              | `Repetier-Server-2.0.2-windows-arm64.exe` |
| macOS (Apple Silicon)      | `Repetier-Server-2.0.2-macos-arm64.pkg`   |
| macOS (Intel)              | `Repetier-Server-2.0.2-macos-x64.pkg`     |
| Linux 64-bit Intel/AMD     | `Repetier-Server-2.0.2-linux-amd64.deb`   |
| Linux 64-bit ARM           | `Repetier-Server-2.0.2-linux-arm64.deb`   |
| Linux 32-bit ARM (armhf)   | `Repetier-Server-2.0.2-linux-armhf.deb`   |
| Linux 32-bit ARM (armel)   | `Repetier-Server-2.0.2-linux-armel.deb`   |
| Linux 32-bit Intel         | `Repetier-Server-2.0.2-linux-i386.deb`    |

Not sure which Linux package you need? See
[Which Linux package do I need?](https://github.com/repetier/Repetier-Server#which-linux-package-do-i-need)

> [!WARNING]
> Back up your data before upgrading from 1.x. The storage format has changed, and older versions
> will lose a lot of data if you revert.

## Highlights of version 2.0

- All features unlocked for everyone, no license key needed.
- Improved frontend design.
- Bambu Lab printers supported (beta).
- New webcam management supporting more webcam types and sources.
- Maintenance tasks and per-printer notes.
- Klipper: better time prediction, heightmap and named fans.
- Printer and server logs in the user interface.
- Folders for G-code storage.

## Important dates

- **30 June 2027:** The automatic update check and the Repetier-Informer push service are switched
  off. Repetier-Server keeps working after that date.

## Raspberry Pi Image

A ready-to-use SD card image with Repetier-Server 2.0.2 is available for the Raspberry Pi:
`Repetier-Server-Image_2_0_2_v40.img.xz`. It is based on Raspberry Pi OS Trixie.

> [!IMPORTANT]
> The image has a default user **repetier** with the password **repetier**. Change the password
> after the installation for security reasons!

Installation and setup are described in the
[Raspberry Pi image guide](https://github.com/repetier/Repetier-Server/blob/main/docs/RASPBERRY-PI-IMAGE.md).

## Legal

By installing Repetier-Server you accept the
[EULA](https://github.com/repetier/Repetier-Server/blob/main/LICENSE.md). See also the
[privacy policy](https://github.com/repetier/Repetier-Server/blob/main/PRIVACY.md) and the
[third-party notices](https://github.com/repetier/Repetier-Server/blob/main/THIRD-PARTY-NOTICES.md).
