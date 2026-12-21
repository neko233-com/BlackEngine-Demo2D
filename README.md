# BlackEngine Demo2D

Standalone pure-Wang **Vampire-Survivors-style cel/anime roguelike** demo for
offline / Android-APK visual acceptance. No MuMu / adb on this machine:
**emulator run 未验证**. All evidence below is offline software-raster PNG plus
deterministic `frame_hash`.

## Why standalone

Its own Git repository, consumed as a demo, not a module inside BlackEngine.
`wang.toml` declares no dependency: BlackEngine's `package.entry` is a hub
executable with no public library surface. The demo carries its own software
framebuffer, toon renderer, and stored-DEFLATE PNG writer. No Vulkan FFI, no
wall clock, no random source.

## Run from the demo root

The commands assume adjacent Wang and BlackEngine checkouts. The guard resolves the host compiler and sets a deadline.

```powershell
. ../BlackEngine/scripts/guard.ps1
$w = Get-Wang
$test = "tests/demo_2d.test.wang"
Invoke-BeProcess $w @('check','src/main.wang') 30
Invoke-BeProcess $w @('test',$test,'-j','1') 170
Invoke-BeProcess $w @('test',$test,'-j','1','--native') 150
Invoke-BeProcess $w @('build-bin','src/main.wang','--backend','native','--no-plugins','-o','build/proof/demo') 120
$exe = 'demo2d'
if ($IsWindows) { $exe += '.exe' }
Invoke-BeProcess (Join-Path $PWD "build/proof/demo/$exe") @() 90
```

## Compare one gameplay state

Open `build/shots/demo2d-mid.png` (160×90) and `build/shots/demo2d-dusk.png` (320×180).
Both use the same gameplay tick. The smaller frame follows the player. The dusk
view shows the entire arena below a moonlit forest. The lantern keeper, enemies,
gems, shots and HUD use the same data. The compact start and end frames are
`demo2d-start.png` and `demo2d-end.png`.

The PNG writer preserves the original RGB bytes and emits uppercase chunk names.
Enemy spawns on vertical edges now use arena height. The old width-based range
allowed spawns beyond the bottom of the map and changed the replay.

## Gameplay contract

- Top-down arena, 30x18 tiles (8 px), viewport 160x90, camera clamps/follows.
- `Step(state, input, dt)` is pure; `time` comes only from accumulated `dt`;
  RNG is an explicit LCG seed inside the state. No wall clock, no global random.
- Auto attack fires at the nearest enemy; bullets, orbiting orbs, lifesteal and
  attack speed come from three-choose-one upgrades (`ChooseUpgrade(id)`).
- Enemies spawn in waves from the seed, chase the player, and deal contact
  damage; hp / shield / death / `Restart(seed)` are all deterministic.
- Gems grant XP; levelling pauses the sim into status `upgrade` with three
  explicit option ids.
- `RunDemo(verbose)` returns `VSReport { frames, score, kills, level, time,
  hash_stable }`; `hash_stable` compares three frame hashes across two
  independent replays.

## Anime rendering

`src/anime.wang` is a pure renderer: `(AnimeScene, AnimePalette) -> AnimeFrame`.
No `fs`, no clock, no RNG, no global mutable state. It provides 3-4 tone cel
shading, outline dilation (`AnimeOutline`), Q-chibi sprites with faces, sky
gradient + parallax, particles / speed lines, a pixel-font HUD, and two
palettes (`HOT` / `DAY`). `AnimePngEncode` returns bytes as a pure list.

## Verification

macOS VM and native tests passed 8/8 each. The native AOT executable reported
`score=158 kills=10 level=2 status=upgrade hash_stable=true`. Tests include a
pixel-level RGB fixture, spawn bounds, the dusk camera and compact replay.
Windows, Linux, Android, emulator and device execution remain unverified.