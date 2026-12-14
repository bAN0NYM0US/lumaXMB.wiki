# Building on macOS

These steps rebuild `lumaXMB-Installer-2.57.vpk` (the one unified
build) from the tree in the repository's `Build/` folder. They use
only Python 3's standard library plus `curl`/`unzip` — no Windows
tooling involved.

## Prerequisites

- macOS with the Xcode Command Line Tools (provides `python3`, `git`,
  `curl`, `unzip`):

  ```bash
  xcode-select --install
  ```

  (Homebrew's `python3` also works.)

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

## Building the Companion app for macOS

The desktop Companion is published prebuilt in the
[`companion-2.0-macos`](https://github.com/bAN0NYM0US/lumaXMB/releases/tag/companion-2.0-macos)
release (`lumaXMB-Companion-macOS.dmg`, Apple silicon, macOS 12+).
To build it yourself from the shared sources in `Companion/` in the
repository instead:

Prerequisites: Python 3.12 with Tk. The first build downloads the
build dependencies (PyInstaller, Pillow, numpy) into a local
virtualenv from `Companion/requirements.txt`.

```bash
git clone https://github.com/bAN0NYM0US/lumaXMB.git
cd lumaXMB/Companion

python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m PyInstaller --noconfirm --clean companion-macos.spec
codesign --force --deep -s - "dist/lumaXMB Companion.app"
```

Run `dist/lumaXMB Companion.app`, or run from source:

```bash
.venv/bin/python companion.py
```

Settings, the pairing key and logs live in
`~/Library/Application Support/lumaXMB Companion/`.

Optional: make the distributable disk image yourself:

```bash
mkdir dmg-root
cp -R "dist/lumaXMB Companion.app" dmg-root/
ln -s /Applications dmg-root/Applications
hdiutil create -volname "lumaXMB Companion" -srcfolder dmg-root \
    -ov -format UDZO lumaXMB-Companion-macOS.dmg
```

Smoke test (opens the window, walks every tab, writes a JSON report
and closes):

```bash
.venv/bin/python companion.py --smoke-test --report report.json
```
