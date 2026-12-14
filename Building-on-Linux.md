# Building on Linux

These steps rebuild `lumaXMB-Installer-2.57.vpk` (the one unified
build) from the tree in the repository's `Build/` folder. They use
only Python 3's standard library plus `curl`/`unzip` — no Windows
tooling involved.

## Prerequisites

Debian/Ubuntu:

```bash
sudo apt update && sudo apt install -y python3 git curl unzip
```

Fedora:

```bash
sudo dnf install -y python3 git curl unzip
```

## 1. Get the tree

```bash
git clone https://github.com/bAN0NYM0US/lumaXMB.git
cd lumaXMB/Build
```

## 2. Build and verify

```bash
bash tools/build-2.57.sh
```

On the first run the script downloads reference payloads from a
previous public release (they embed original build‑machine
identifiers inside the shipped binaries/metadata, so they are not
stored in the repository — see `Build/README.md`), hash‑verifies
them against `assets/bundle/manifest.json`, and caches them in
`.cache/`. It then builds the inner package deterministically from
`inner-src/` and packs the outer VPK. Later builds run offline.

Expected verification lines:

```
OK   assets/bundle/resources.zip
OK   inner frontend eboot.bin
OK   assets/bundle/LUMAPSP01.vpk
OK   assets/bundle/LUMAXMB01.vpk
packed 38 files -> out/lumaXMB-Installer-2.57.vpk (...)
SHA-256: <hash of your build>
DONE: out/lumaXMB-Installer-2.57.vpk
```

Packing is deterministic (fixed zip timestamps/order): the same
contents produce the same bytes on any machine.

## 3. Install and test

Copy `out/lumaXMB-Installer-2.57.vpk` to your Vita (USB via
VitaShell or FTP), install it, and run Test Utility. It detects
your system automatically — there is only one build to download.
Autoboot works and can be used.

## Editing assets

- Outer installer assets (images, sounds): edit under `Build/vpk-src/`,
  then re-run `bash tools/build-2.57.sh`.
- Inner assets: edit under `Build/inner-src/LUMAXMB01/`. The script
  rebuilds the inner package from `inner-src/` and hash‑verifies it
  against `assets/bundle/manifest.json` — if you changed inner files,
  the verification will stop until the manifest hashes (and the
  constants embedded in the outer installer) are updated. See
  `Build/README.md` and `Build/reports/UPDATE-2.57.md`.
- The executables in `vpk-src/` are the shipped/patched SELF
  binaries. Converted ELFs are in `Build/elf/merged/` and Ghidra
  pseudo‑C in `Build/decompiled/merged/` for inspection
  (`Build/tools/fself_extract.py` converts any `.suprx`/`.skprx`/`eboot.bin`).

## Unpack a .vpk yourself

```bash
unzip your-file.vpk -d unpacked/
```

## Building the Companion app for Linux

The desktop Companion is published prebuilt as
`lumaXMB-Companion-Linux.appimage` in the
[`companion-2.0-macos`](https://github.com/bAN0NYM0US/lumaXMB/releases/tag/companion-2.0-macos)
release (the same release as the macOS DMG). To build it yourself
from the shared sources in `Companion/` in the repository instead:

Prerequisites: Python 3.12 or newer with Tkinter, plus `git` and
`curl`. On Debian/Ubuntu e.g.:

```bash
sudo apt install -y python3.12 python3.12-tk git curl
```

Optional runtime tools, used only when present: `xdg-utils` (open
the log folder), `udisks2` (`udisksctl`, for ejecting the Vita's
drive) and `paplay`/`aplay` (sound previews). The app needs a
display (X11, or Wayland through XWayland — it is a Tk app).

```bash
git clone https://github.com/bAN0NYM0US/lumaXMB.git
cd lumaXMB/Companion

./build-appimage.sh
```

The script creates `.venv-linux/`, installs
`Companion/requirements.txt` (PyInstaller, Pillow, numpy) into it
on first run, fetches `appimagetool` into `.tools/` if needed, and
produces `dist/lumaXMB-Companion-Linux.appimage`. If your Python
3.12+ with Tkinter is not found automatically, point the script at
it: `PYTHON=/path/to/python3.12 ./build-appimage.sh`.

Run it:

```bash
chmod +x dist/lumaXMB-Companion-Linux.appimage
./dist/lumaXMB-Companion-Linux.appimage
```

Or run from source:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python companion.py
```

Settings, the pairing key and logs live in
`~/.config/lumaxmb-companion-linux/` (`$XDG_CONFIG_HOME` if set);
pulled log bundles default to
`~/Documents/lumaXMB Companion for Linux/logs/`.

Smoke test (opens the window, walks every tab, writes a JSON report
and closes; headless example with Xvfb):

```bash
xvfb-run .venv/bin/python companion.py --smoke-test --report report.json
```
