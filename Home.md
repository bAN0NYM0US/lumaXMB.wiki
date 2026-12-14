# lumaXMB wiki

Welcome to the lumaXMB project wiki. lumaXMB is an alpha-stage XMB-style
shell for the PlayStation Vita.

## Building

- [[Building on macOS]]
- [[Building on Linux]]

The `Build/` folder in the repository holds the current unified
**2.57** build tree: exact shipped assets, the unpacked inner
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
