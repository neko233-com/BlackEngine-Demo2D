# Demo2D — deterministic cel/anime roguelike (Vampire-Survivors style)

## Scope

Standalone Git repo (`BlackEngine-Demo2D`). Pure Wang, software raster only.
Render core (`src/Anime.wang`) has **no fs import**; PNG file IO lives only in
the proof runner and tests. No wall clock, no random source, no global mutable
state, no graphics FFI. Everything is a function of `(state, input, dt)` plus an
explicit seed carried inside the state.

## Gameplay contract

| item | value / rule |
|---|---|
| arena | 30 x 18 tiles, 8 px tiles, world 240 x 144 |
| viewport | 160 x 90 px, camera follows player and clamps to world |
| fixed clock | `dt = 1/60`; `time` is accumulated from `dt` only |
| movement | digital `InputState { up, down, left, right }`, 46 px/s, diagonal normalized |
| waves | spawn interval `70 - level*5` ticks (min 22); up to 3 per wave; cap 40 |
| RNG | explicit LCG seed in `GameState`; no global random, no wall clock |
| enemies | 3 kinds (normal / brute / bat), Manhattan-normalised chase, contact damage |
| auto attack | nearest target, 1..5 bullet spread, cooldown `36 - speed_lvl*6` ticks |
| weapons | orbiting orbs (integer 16-step cos/sin table), bullets, lifesteal, attack speed |
| drops | gems magnet toward player, grant XP; every 7th kill drops a heal/shield gem |
| level up | `xp >= xp_next` -> status `upgrade`, three explicit ids (1..6) from seed |
| upgrade | `ChooseUpgrade(state, id)` — explicit id + `if` chain (orbs / shots / lifesteal / speed / vitality / heal) |
| death / restart | hp <= 0 -> status `dead`; `Restart(seed)` rebuilds a fresh deterministic run |
| score | +10 per kill, +2 per gem, +50 per level; also reported: kills, level, survival time |

## Anime / cel rendering (`src/Anime.wang`)

- **Q-chibi sprites**: player = radius-5 head + 6x4 body; enemies = radius-4 head + body.
  Each Q character gets face pixels (eyes + smile/frown) drawn after shading.
- **Cel shading**: `LEVELS = 4`; light ramp from a diagonal luminance, plus an
  upper-left highlight and lower-right shadow terminator. A 4-slot
  `AnimeToneTracker` records which tone levels were actually used (`levels` field).
- **Outline**: `AnimeOutline` does 4-neighbour edge detection and outward
  dilation into `outline` colour, counting `outline_pixels`.
- **Sky + parallax**: vertical sky gradient plus two camera-derived triangular
  ridges at different drift rates; far silhouettes are drawn above `HORIZON`.
- **Particles / speed lines**: positions from `HashInt(seed + frames*k)`, so
  they move deterministically with the tick counter and explicit seed.
- **Pixel font HUD**: 3x5 digits + HUD alphabet; HP / shield / XP bars,
  `LV`, `K`, `T`, `SCORE`, palette tag, and `LEVEL UP` / `GAME OVER` panels.
- **Two palettes**: `AnimePaletteHot` ("HOT", warm battle) and
  `AnimePaletteDaily` ("DAY", cool slice-of-life). Switching palette changes
  `frame_hash`.
- **API (PascalCase)**: `AnimeRenderScene`, `AnimePaletteHot`,
  `AnimePaletteDaily`, `AnimeOutline`, `AnimePngEncode`, `PackRgb`.

## Determinism / purity rules

- No top-level `var`; tunables are `let` constants. XOR/CRC tables are rebuilt
  per encode (AOT-safe, no global mutable List).
- `Step` deep-copies enemies, bullets, gems, choices and picks. `prev` is never
  mutated. Camera is derived from player position, not smoothed by wall time.
- Spawns, gem roll, upgrade options and particles all derive from the seed in
  state. Replaying the same seed + same bot input + same upgrade policy yields
  the same `frame_hash`.
- `frame_hash` is a deterministic polynomial over the RGB buffer mod a large
  prime; int64 wrap can print a negative value, still bit-stable.
- Physics here uses float64 positions/time because the task specifies dt
  accumulation. The BlackEngine main-repo fixed-point physics rule applies to
  the engine itself; this standalone demo keeps float64 and is validated by
  interpreter/native frame-hash equality instead.

## Three PNG proofs

`RunDemo(verbose)` writes three compact frames and a review image to `build/shots/` and returns
`VSReport`. Each `FrameProof` carries `hash`, `non_black`, tone `levels`,
`outline`, entity counts, status and `png_ok` (PNG signature read back).

- `demo2d-start.png` — initial state, no enemies, score 0.
- `demo2d-mid.png` — live combat: enemy crowd, bullets, XP gems.
- `demo2d-end.png` — upgrade (`status = upgrade`) or death settlement.

`hash_stable` replays the whole scripted timeline a second time with no IO and
compares all three hashes. Tests re-read each PNG and assert signature,
non-black pixels, 3-4 tone levels, outline pixels and palette name.

## Art review and macOS results

The same mid-combat snapshot also produces `demo2d-dusk.png` at 320×180,
using a full-arena view and a bespoke pixel-art forest, lantern keeper
and slimes. Vertical-edge spawns now use arena height. The compact frames
measure nonzero RGB channels, with 43,200 channels per image.

```
score=158 kills=10 level=2 status=upgrade frames=878
start=-7507857253021007 mid=-8700433875575902 end=-5852624857886565
hash_stable=true
```

See [host verification](../README.md) for the strict Wang VM, native test
and AOT commands.

## Boundaries

- APK / wasm: drive `Step` + `AnimeRenderScene` directly; use `AnimePngEncode`
  only when a byte blob is needed. **Do not call `RunDemo` / `SavePng`** —
  those use `fs` and exist only for offline proof generation.
- PNG saving happens in `main.wang` proof layer and tests, never in `Anime.wang`.
- No Android emulator / adb on this host: on-device and MuMu runs **未验证**.