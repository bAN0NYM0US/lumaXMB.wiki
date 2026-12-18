# lumaXMB wiki

Welcome to the lumaXMB project wiki. lumaXMB is an alpha-stage XMB-style
shell for the PlayStation Vita.

## Building

- [[Building on macOS]]
- [[Building on Linux]]

The `Build/` folder in the repository holds the current unified
**2.58** build tree: exact shipped assets, the unpacked inner
packages, ELF conversions and decompiled output for every executable,
and the pack/verify tools. There is one build now — a single VPK
that detects your system automatically at install time, with legacy
profiles retained inside the package. Windows build instructions are
intentionally not provided.

## Status note

The current code in `Build/` is the recovered/merged tree documented
in `Build/reports/`. Everything except the C code is the exact
shipped material; decompiled output from the recovered ELFs is a
reconstruction aid, not the original source. Autoboot works and can
be used. See `Build/README.md` in the repository.

## Installing

Install the VPK in VitaShell, open Test Utility, and choose
**Install or update lumaXMB**. That single click installs everything
(permanent sessions, Return to XMB, autoboot, Adrenaline helper) and
the Vita reboots automatically into lumaXMB. If a game fails to
launch, reboot once — autoboot reinitializes the backend services.
Hold Circle during boot to open LiveArea for that boot only; as a
failsafe, boot with plugins disabled.

Inside lumaXMB, UsagiForge combines the UsagiPKGi and VitaForge
catalogs (bundled for offline use). Its download progress indicator
isn't working yet — return to LiveArea to let downloads finish
installing.

## Companion app

The desktop companion (installer, Wi-Fi updater, Themes editor, Logs
and Media Manager) is published under
[Releases](https://github.com/bAN0NYM0US/lumaXMB/releases): the
Windows build is in `desktop-extras`, and the macOS
(`lumaXMB-Companion-macOS.dmg`, Apple silicon, macOS 12+) and Linux
(`lumaXMB-Companion-Linux.appimage` — make it executable and run it)
builds are both in `companion-2.0-macos`. On macOS, drag the app to
Applications, and right-click Open on first launch if Gatekeeper
warns. Its shared macOS/Linux sources live in `Companion/` in the
repository.

To build the Companion yourself instead of using a precompiled
download, see "Building the Companion app" on [[Building on macOS]]
and [[Building on Linux]].
