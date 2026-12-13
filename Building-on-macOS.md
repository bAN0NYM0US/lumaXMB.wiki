# Building on macOS

These steps rebuild `lumaXMB-Installer-2.55-FW3.65-bc82.vpk` from the
recovered tree in the repository's `Build/` folder. They use only
Python 3's standard library plus `curl`/`unzip` — no Windows tooling.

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
bash tools/build-2.55.sh
```

On the first run the script downloads three payloads from the public
`alpha-2.55` GitHub release (they embed original build‑machine
identifiers inside the shipped binaries/metadata, so they are not
stored in the repository — see `Build/README.md`), hash‑verifies them
against `assets/bundle/manifest.json`, and caches them in `.cache/`.
Later builds run offline.

Expected verification tail output:

```
OK   assets/bundle/LUMAXMB01.vpk
OK   assets/bundle/LUMAPSP01.vpk
OK   assets/bundle/resources.zip
OK   LUMAXMB01 eboot.bin
== packing outer VPK from vpk-src/ ==
packed 37 files -> out/lumaXMB-Installer-2.55-FW3.65-bc82.vpk (...)
== verify against shipped release copy ==
IDENTICAL CONTENTS (37 vs 37 files)
DONE: out/lumaXMB-Installer-2.55-FW3.65-bc82.vpk
```

The verify step compares every file inside your rebuilt VPK against the
shipped release copy. Contents must be identical (zip metadata such as
timestamps may differ — that is normal and harmless).

## 3. Install and test

Copy `out/lumaXMB-Installer-2.55-FW3.65-bc82.vpk` to your Vita (USB via
VitaShell or FTP), install it, and run Test Utility. Keep autoboot off
during alpha testing, as with the shipped build.

## Editing assets

- Outer installer assets (images, sounds): edit under `Build/vpk-src/`,
  then re-run `bash tools/build-2.55.sh`.
- Inner lumaXMB assets: edit under `Build/inner-src/LUMAXMB01/`, then run
  `bash tools/build-2.55.sh --rebuild-inner`. Read the warning in the
  script output/`Build/README.md` first: repacking changes the inner
  `.vpk` hashes, which are also embedded in the outer installer, so also
  update those constants before expecting a real install.
- The executables in `vpk-src/` are the shipped SELF binaries. Converted
  ELFs are in `Build/elf/255-365/` and Ghidra pseudo‑C in
  `Build/decompiled/255-365/` for inspection
  (`Build/tools/fself_extract.py` converts any `.suprx`/`.skprx`/`eboot.bin`).

## Unpack a .vpk yourself

```bash
unzip your-file.vpk -d unpacked/
```
