# lumaXMB wiki

Welcome to the lumaXMB project wiki. lumaXMB is an alpha-stage XMB-style
shell for the PlayStation Vita.

## Building

- [[Building on macOS]]
- [[Building on Linux]]

The `Build/` folder in the repository holds the recovered 2.55
(FW 3.65) tree: exact shipped assets, the unpacked inner packages,
ELF conversions of every executable, and the pack/verify tools.
Windows build instructions are intentionally not provided — Windows
support is being phased out.

## Status note

The `Build/` material was recovered from the shipped VPK on
2026-12-13. Everything except the C code is the exact shipped files.
The original C source is not contained in a VPK; decompiled output
from the recovered ELFs is a reconstruction aid, not the original
source. See `Build/README.md` in the repository.
