# Demo2D — design & verification

## Scope

Standalone Git repo (`BlackEngine-Demo2D`). Pure Wang, software raster only.
The gameplay demo is a small deterministic top-down collectathon: move with four
digital actions, collide with brick walls, avoid a patrolling enemy, collect
five coins. Everything is a function of `(state, input, dt)`.

## Constants

| item | value |
|---|---|
| viewport | 160 x 90 px |
| tile | 8 px |
| map | 30 x 18 (world 240 x 144) |
| fixed dt | 1/60 s |
| player half-extent | 3 px |
| move speed | 40 px/s (diagonal normalized) |
| enemy speed | 18 px/s, patrol x = 4.5..7.5 tiles at y = 14.5 tiles (off the coin route) |
| coins | 5, at cells (4,3), (13,2), (14,14), (24,7), (26,15) |

## Purity rules

- No `var` globals; all tunables are `let` constants.
- No `os.monotonic_ms`, no random, no host keyboard inside `step`.
- Collected-coin list is copied per step, never shared/mutated across states.
- Camera is derived from player position (clamped), not smoothed by wall time.
- XOR/CRC helper tables are built locally per encode and passed down, so the
  AOT backend never relies on a global mutable list surviving across calls.

## Visual proof / reproducibility

`run_demo(verbose)` saves three PNGs under this repo's `build/shots/` and
returns `Demo2DReport`. Each `FrameProof` carries the frame `hash`, a
`non_black` pixel count and `png_ok` (PNG 8-byte signature read back from
disk). `hash_stable` re-runs the whole scripted timeline and compares all three
hashes. The hash is a deterministic polynomial over the RGB buffer (mod a
large prime); Wang int64 wrap can make the printed value negative, which is
still bitwise stable across runs.

## Observed result (this machine)

```
demo2d score=5 collisions=35 frames=689 status=win
start hash=-958538792613861   non_black=43200 png_ok=true
mid   hash=-488109207185043   non_black=43200 png_ok=true
end  hash=-8502469007044872 non_black=43200 png_ok=true
hash_stable=true
```

PNG files: ~43.4 KB each, 160x90 RGB8, stored DEFLATE. Interpreter proof test
~50 s on this host (PNG encode dominates); native test ~1 s.

## Verification commands

From this repo root, with absolute compiler path:

```powershell
$w = "$env:USERPROFILE\Desktop\Code\neko233-Projects\wang\target\debug\wang.exe"
& $w check src\main.wang
& $w test tests\demo_2d.test.wang -j 1
& $w test tests\demo_2d.test.wang -j 1 --native
```

Results are recorded in the final agent report. No Android emulator or adb on
this host: **未验证** on-device / MuMu run.