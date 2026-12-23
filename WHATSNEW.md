# What's new

## 0.9.2 (2026-12-23)

* **The mana sphere colour fix no longer touches the simulation.** Up to 0.9.1
  it refreshed the sphere's sprite in the game state every turn. That also
  updated the size of its hit box, and in some recordings of the original a
  different damage value followed from it - the 0.9.1 notes, which called the
  sprite index the only difference, were wrong. The colour is now corrected
  when the sphere is drawn, in all renderers; the entity stays as it is.
  `game.fixManaSphereColour` (default `true`) works as before.
  `regression-config.json` no longer needs to switch it off.
  The same fix is offered to the base project as pull request 633.

## 0.9.1 (2026-09-28)

* **Merged upstream `development` (c769164, 57 commits)** - decompilation
  fixes (archer, invisibility, castle countdown, sub_33C70, sub_3A8B0,
  sub_10C80, sub_1C310), the signed byte union that brings back dead code
  such as the transparency render, the `rotIdx` -> `visibilityIdx` rename and
  the rewritten regression test runner with DOSBox-X recordings of levels 1-5.
  With the option below switched off this fork passes the same 40 of 42
  regression tests as upstream (levels 22 and 25 fail there too); the GPU
  renderer and the fixed simulation rate do not move the simulation.
* **`game.fixManaSphereColour`** (default `true`) - the mana sphere colour
  fix from 0.8.2 is now optional. `false` restores the original behaviour,
  where a resting sphere keeps its previous owner's colour.
  `regression-config.json` sets it to `false`, because the regression tests
  compare memory against recordings of the original, and the refreshed
  sprite index (`word_0x5A_90`) is the only difference they found.
* **F8** - The exit warp trail is kept at 16 bits per channel instead of 8.
  The trail moves towards the world by `1 - exp(-dt/decay)` per frame, about
  1.2 % at 60 fps with the default 1400 ms - three steps of a 255 step
  channel. Once trail and world came closer than roughly 85 steps the
  increment rounded to zero: the fade stalled on a faint ghost until
  something larger pushed it out, and because the rounding lands per channel
  an even fade could break into patches. Costs one buffer pair more, 32 MB
  instead of 16 at 4K. Dithering the rounding away was the alternative -
  which is the grain this design moved behind the palette resolve to avoid.

## 0.9.0 (2026-09-10)

* **Merged upstream `development` (52e0c1b, 48 commits)** - the network rework,
  multiplayer scores, popup messages and "fix load game" from the base project.
  Upstream's renames (`ColourLookupTable_F6EE0`, `ProjectionVertex`,
  `ptrMemoryBuffer_E9C3C`) are applied to this fork's files. The GPU world frame
  is byte-identical to 0.8.2 after the merge (0 of 921600 indices differ).
* **`--test_renderers` switches the GPU stages off by itself.** The renderer
  regressions compare the HD software renderer against the original one on the
  CPU; since the stages default to on (0.8.1) the HD image lived on the GPU and
  every pixel differed - the suite had been failing silently, including against
  the 0.8.2 release. The mode now forces the stages off whatever the
  configuration says. 16/16 with the unchanged test configuration.

## 0.8.2 (2026-09-06)

Fixes and changes since 0.8.1. Findings from the external code review of the
D3D11 renderer are referenced as F1..F8.

### GPU renderer

* **F1** – The terrain atlas upload no longer reads past the end of the
  texture buffer with high-res (128 px) textures. The upload is clamped to
  the buffer that owns the atlas; an unknown buffer uploads nothing instead
  of reading out of bounds.
* **F4** – The terrain atlas on the GPU is invalidated whenever the block
  graphics are reloaded (day / night / cave sets), so a graphics change no
  longer leaves the previous set on screen.
* **F5** – The 1024 texel sky no longer repeats every 256 texels: the
  column steps are accumulated modulo the texture size, as the software
  renderer does. Sky rows are bit-identical to the software renderer at
  roll 0 / 40 / 2000; the 256 texel sky is unchanged.
* **F3** – Sprite atlas lookups are clamped to the sprite's own atlas entry.
  A strongly minified, rolled sprite could read texels of the neighbouring
  entry.
* The sprite fog shade is computed in 64 bits. With the wider fog band it
  overflowed at view distance 3 and 4; the GPU rejected those sprites and
  the CPU drew them with a garbage shade against the cleared viewport -
  beige creatures showing through terrain.
* Every sprite the GPU hooks hand back to the CPU blit is logged
  (`SpriteReject ...`, first 50); such a fallback is a visible defect.
* The shadow pass of big animated sprites is consumed as a no-op on the GPU
  path, matching the original (whose big-sprite blit never drew it), instead
  of being handed back to the CPU blit.

### Rendering

* The distance fog band scales with the view distance. The original fades
  from 15 to 19 tiles of a 20 tile range; at view distance 4 the band had
  shrunk to one tile right at the cut-off and the landscape popped in.
  Configurable via `gameDetail.fogStartFraction` (0.75) and
  `gameDetail.fogEndFraction` (0.95); bit-identical to the original
  constants at view distance 1.

### Simulation

* Mana spheres show the colour of their real owner. The sprite index that
  encodes owner colour and size was only refreshed while a sphere moved and
  while an inherited flag was clear, so a resting sphere kept its old colour
  after an owner change while balloons of the real owner collected it. The
  refresh now runs once per tick.

### Features

* **F12** switches the terrain and sky texture set (CD 32 px / high-res
  128 px) at run time. Sprites keep the set they were loaded with.

### Diagnostics

* `--dump_world_frame <tick>` also writes the raw palette indices
  (`WorldFrame-<backend>.idx`) and the shading tables (`Tables.bin`).
* `--toggle_hd_textures_at <tick>` for deterministic texture-set dumps.

### Known open issues

* Fogged sprites can render too dark on the GPU (shade row ~30 instead of
  ~12 for the same texel); cause not yet isolated.
* Gouraud shaded terrain (raster mode 5) deviates from the software renderer
  in some levels (Level 8: ~22 % of pixels).
* Review findings F2 (CPU fallback sprites lose painter order), F6 (colour
  index 0 treated as "not drawn by the CPU") and F7 (transparent UI blends
  against the cleared viewport) are open. F6 and F7 share a fix: read the
  world indices back before the UI is drawn. F8 is fixed, see Unreleased.
