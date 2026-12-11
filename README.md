# BlackEngine Demo2D

Standalone pure-Wang 2D gameplay demo for offline / Android-APK visual acceptance.
No MuMu / adb on this machine: **emulator run 未验证**. All evidence below is
offline software-raster PNG plus deterministic `frame_hash`.

## Why standalone

This is its own Git repository, consumed as a demo, not a module inside the
BlackEngine main repo. `wang.toml` intentionally declares no dependency:
BlackEngine's `package.entry` is its hub executable (`src/main.wang`) with no
public library surface, so importing it as a package would not expose tilemap /
image helpers. The demo therefore carries a minimal software framebuffer,
brick tilemap renderer, stored-DEFLATE PNG writer and FNV frame hash directly
in `src/main.wang`. No Vulkan FFI, no wall clock, no random source.

## Run

```powershell
$w = "$env:USERPROFILE\Desktop\Code\neko233-Projects\wang\target\debug\wang.exe"
& $w check src\main.wang
& $w run src\main.wang
& $w test tests\demo_2d.test.wang -j 1
& $w test tests\demo_2d.test.wang -j 1 --native
```

`run` / `test` produce three deterministic frames in the repo's own
`build/shots/`:

- `demo2d-start.png` — initial state, 0 score, 0 collisions
- `demo2d-mid.png` — after movement / first wall contact
- `demo2d-end.png` — after score (all five coins, status `win`)

## Gameplay contract

- Top-down 30x18 brick tilemap (8 px tiles), viewport 160x90, camera clamps to
  world bounds and follows the player.
- `InputState { up, down, left, right }` is passed explicitly; the simulation
  never reads a real keyboard, wall clock or random source.
- `step(state, input, dt)` is a pure `(state, dt)` function: it returns a new
  `GameState` and copies the collected-coin list. No global mutable state.
- Wall contact is axis-separated AABB-vs-tile and increments `collisions`.
  A patrolling enemy resets the player to spawn on contact. Five coins give
  score and flip status to `win`.
- `run_demo(verbose)` returns `Demo2DReport { frames, score, collisions,
  hash_stable }`; `hash_stable` compares the three frame hashes of two full
  independent replays of the same scripted input timeline.

## APK / wasm note

The simulation, renderer and PNG encoder are pure Wang over integer lists and
`fs.write_bytes`; they do not link platform graphics FFI. The same entry can be
driven by an Android-host action bridge by feeding `InputState` into `step`
and blitting the framebuffer. Actual APK packaging / adb / MuMu validation is
[blocked] not installed on this machine.
## Verified here

`wang check src/main.wang` green; interpreter `wang test ... -j 1` 3/3 green
(~50 s); native `wang test ... -j 1 --native` 3/3 green. Demo run prints
`score=5 collisions=35 status=win hash_stable=true`; all three PNGs pass
signature + non-black checks. No MuMu / adb run: **未验证**.
