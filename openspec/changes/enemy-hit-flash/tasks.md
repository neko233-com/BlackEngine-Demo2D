## 1. Implementation
- [x] 1.1 Add bounded, deeply copied flash state and damage clock.
- [x] 1.2 Carry flashes into the software renderer and document snapshot changes.
- [x] 1.3 Cover damage paths, lifetimes, snapshot isolation and rendered pixels.

## 2. Verification
- [x] 2.1 Run strict OpenSpec validation and interpreter/native regression tests.

Windows x64: `wang check src/main.wang` passed. `wang test tests -j 1`
and the same command with `--native` passed 17 cases in three files each,
no skips or unsupported files. OpenSpec strict passed 2/2. The four 160×90
PNGs had matching SHA-256 across both backends. Drawing.Bitmap decoded
all four; in demo2d-hit.png, (95,44) and (111,44) were pure white and the
empty corner (107,40) retained the floor RGB (122,88,66).
