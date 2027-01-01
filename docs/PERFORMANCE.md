# Performance

The target is 60 frames per second on an iPhone, 30 at the least, and a fast first load.
Numbers here are measurements, each with where it was taken. The one device result is
the owner's reports of the milestone 0 and 1 builds; the milestone 1 report gave no
frame rate, and the milestone 2 build has not been on a device.

## Budgets enforced by CI

| Budget | Limit | Now | Where |
| --- | ---: | ---: | --- |
| Game module, gzip | 220 KB | 191.0 KB | `tools budget` |
| Scripts, gzip | 45 KB | 40.3 KB | `tools budget` |
| Styles, gzip | 4 KB | 1.9 KB | `tools budget` |
| Script time per steady frame | 4 ms | 0.5 to 0.6 ms | browser test, DevTools `ScriptDuration` |

The module's limit was 160 KB for milestone 0, when the module weighed 88 KB and held
a meadow and a walk. Milestone 1 added the whole game (items, farming, crafting,
villagers, quests, saves, and every text in two languages: 34 KB of source) and brought
it to 148 KB. The limit was raised on purpose to 220 KB, to leave milestone 2 room
without letting growth go unnoticed. Milestone 2 used most of that room: three places,
three villagers, four activities and 22 quests brought the module to 191 KB, between 3
and 9 KB per step. Milestone 3 will need the limit raised again or the module trimmed.
Where the weight sits inside the module has still not been measured; the texts are
80 KB of source in two languages and the likeliest place to look.

The scripts grew by 6 KB: blood-web's audio adapter.

Script time is everything the page's main thread runs for a frame: blood-web's runtime,
the island (simulation ticks, pose, camera, encoding the frame) and the adapter replaying
about 2 KB of commands. It was measured in headless Chromium on a 4-core cloud VM. It
does not include the GPU's work.

## What a first visit downloads

Measured on the built site, 2027-01-01:

| File | Raw | Gzip |
| --- | ---: | ---: |
| `game.wasm` | 472 KB | 192 KB |
| blood-web boot runtime | 32 KB | 12 KB |
| blood-web lazy chunks (host, net, motion) | 48 KB | 17 KB |
| WebGL2 adapter, patched, unminified | 21 KB | 5 KB |
| Audio adapter, unminified | 23 KB | 6 KB |
| `index.html` and styles | 7 KB | 2 KB |

The first frame then uploads 1.6 MB generated in the module: 1.1 MB of ground vertices,
0.3 MB of paper texture, the tree and figure meshes and the shaders.

## Frame rate

| Where | Target | Frames per second |
| --- | --- | ---: |
| Headless Chromium, SwiftShader (software WebGL), 390 by 844 at 1x, milestone 0 | 390 by 844 | about 18 |
| Same, milestones 1 and 2 | 390 by 844 | about 15 |
| Same, at 3x with high detail, both milestones | 780 by 1688 | about 10 |
| iPhone, Safari, milestone 0 build (owner's report, 2027-01-01; model and settings not recorded) | | a constant 60 |

Software WebGL pays for every pixel of the ink pass on the processor, so these are a
floor for the pipeline and say nothing about a phone's GPU. The browser test does not
assert a frame rate for that reason.

## What to look at on an iPhone

The milestone 0 build held 60 frames per second on the owner's iPhone. Milestone 1
draws more: 72 plants, props, the garden, two villagers and the goal's beacon in both
geometry passes, and one more matrix multiply per pixel in the ink pass. How many
triangles that adds per frame has not been counted. The frame-rate counter is at the
top left of the game.

1. With **Graphics: high** (the default), standing still and then walking among trees.
2. With **Graphics: low**.
3. At the easel, while the ink and then the paint spread.
4. After ten minutes of play: is the phone warm, does the rate hold?
5. Following a signpost: is there a hitch when the new place comes up?
6. At Mill Brook, looking across the pond.

High detail draws at 2 pixels per CSS pixel with a 2048-pixel shadow map and eight
outline directions; low at 1.25 with 1024 and four. If high does not hold 60, the first
things to try are a 1.5x target and a smaller shadow map; the ink pass reads 20 texels
per pixel of geometry at high detail and 12 at low.
