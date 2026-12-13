# ZENITH

**Reach Beyond Vanilla.** A premium, native Minecraft launcher for Windows.

[**Download the latest ZENITH installer →**](https://github.com/joeljoshuaa/zenith-launcher/releases/latest)

![ZENITH home screen](docs/home.png)

---

## Download

Open the [latest release](https://github.com/joeljoshuaa/zenith-launcher/releases/latest) and pick a file:

| File | Use it when |
| --- | --- |
| `ZENITH-Installer-<version>.exe` | Normal install. Adds ZENITH to your Start Menu and Windows app list, and keeps itself up to date. |
| `ZENITH-<version>-Portable.exe` | Single file, no install. Does not auto-update — download a newer portable build instead. |

Windows 10/11 x64. Builds are not code-signed yet, so SmartScreen may show
“Windows protected your PC” the first time — choose **More info → Run anyway**.

## What you get

- Real Minecraft installs from Mojang's own metadata, with Fabric, Quilt, Forge
  and NeoForge support.
- Microsoft sign-in, the same flow as the official launcher. Your session is
  encrypted at rest with Windows DPAPI.
- Modrinth mods, resource packs, shaders and `.mrpack` modpacks, installed for
  real.
- Per-installation RAM, resolution, Java runtime, JVM arguments and game
  directory.
- World management, a real download manager, and automatic updates for
  installed builds.
- Dark and light themes, five accents, reduced motion — all persisted.

Your data lives in `%APPDATA%\.zenith`. Uninstalling removes the launcher, its
shortcuts and the Windows entry, and keeps your profiles, worlds, mods and
accounts unless you explicitly tick **Also delete launcher data**.

## Updates

Installed builds check this repository's releases shortly after launch and
every few hours. When a new version exists, ZENITH downloads the installer in
the background and installs it only when you choose **Restart & install**.
Portable builds link here instead.

## Requirements

| | |
| --- | --- |
| OS | Windows 10 or 11, x64 |
| Java | Java 21+ for modern Minecraft (older versions may need 17 or 8) |
| Account | A Microsoft account for online play; offline worlds work without one |

ZENITH detects installed Java runtimes and prefers the major version Minecraft
asks for. It does not silently download a Java runtime; if none matches, the
launch fails with a clear message.

## License

ZENITH is proprietary software, free to download and use. The launcher's source
code is not published, and this repository hosts official builds only — see
[LICENSE](LICENSE). Redistributing or repackaging the builds requires
permission.

This repository is not affiliated with or endorsed by Mojang Studios or
Microsoft. Minecraft is a trademark of Mojang Studios. Mods, modpacks and
artwork shown inside ZENITH belong to their respective authors.
