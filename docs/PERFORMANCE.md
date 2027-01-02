# Performance

The target is 60 frames per second on an iPhone, 30 at the least, and a fast first load.
Numbers here are measurements, each with where it was taken. The one device result is
the owner's reports of the milestone 0 and 1 builds; the milestone 1 report gave no
frame rate, and the milestone 2 build has not been on a device.

## Budgets enforced by CI

| Budget | Limit | Now | Where |
| --- | ---: | ---: | --- |
| Game module, gzip | 260 KB | 237.7 KB | `tools budget` |
| Scripts, gzip | 45 KB | 40.3 KB | `tools budget` |
| Styles, gzip | 4 KB | 2.2 KB | `tools budget` |
| Script time per steady frame | 4 ms | 0.7 ms | browser test, DevTools `ScriptDuration` |

The module's limit was 160 KB for milestone 0, when the module weighed 88 KB and held
a meadow and a walk. Milestone 1 added the whole game (items, farming, crafting,
villagers, quests, saves, and every text in two languages) and brought it to 148 KB.
The limit was raised on purpose to 220 KB for milestone 2, which used most of it:
three places, three villagers, four activities and 22 quests brought the module to
191 KB. Milestone 3 (the hours, the weather, the seasons, a fifth place, three
villagers, 16 quests, the sketchbook, the errands and the tutorial) brought it to
224.8 KB, and the limit was raised on purpose again, to 260 KB.

What the limit protects is the first visit, and what it costs was measured:

- **Download.** 224.8 KB is the whole game: at 10 Mbit/s it is under a fifth of a
  second, at 1.5 Mbit/s a little over a second. The 35 KB of room left is worth a
  fifth of a second on the slower line. After the first visit the browser has it.
- **Compile.** `WebAssembly.compile` of the module (549 KB when measured) takes 2 to 3 ms in
  Chromium, at full speed and with the processor slowed four times (median of
  five). Chromium compiles each function the first time it is called, so this is
  the cost of checking the module, not of compiling all of it. Safari was not
  measured.
- **Where the weight is.** Code is about 85% of the module and data 15% (measured
  at milestone 2 by section). The texts are in the code as match arms; they are
  the likeliest place to trim if the limit is reached again.

The scripts grew by 6 KB: blood-web's audio adapter.

Script time is everything the page's main thread runs for a frame: blood-web's runtime,
the island (simulation ticks, pose, camera, encoding the frame) and the adapter replaying
about 2 KB of commands. It was measured in headless Chromium on a 4-core cloud VM. It
does not include the GPU's work.

## Triangles

Counted by `Renderer.triangles()`: what stands in a place for good (ground and its
cover, props, garden, water, trees, plants, rocks), drawn once per pass. A frame
has two passes (shadow and wash), three at Mill Brook on "high" graphics (the
mirror). Figures, crops, furniture and what is in the air come on top and are few.

| Place | Before the added detail | After | Of which ground cover |
| --- | ---: | ---: | --- |
| The Meadow | 77,539 | 132,181 | left out on "low" |
| Hollow | 43,492 | 69,602 | |
| Mill Brook | 42,313 | 74,643 | |
| Quarry Ridge | 29,005 | 57,198 | |
| The Old Orchard | 51,509 | 79,531 | |

A test holds every place under 160,000. On the software renderer the Meadow went
from 17 or 18 frames in three seconds to 15, and the script time per frame from
0.6 to 0.7 ms (more draws). What a phone makes of it has not been measured; the
owner's iPhone held 60 frames per second at milestone 1, with a little over half
of today's triangles and none of the new passes.

## What a first visit downloads

Measured on the built site at the end of milestone 3, with `gzip -9` (the budget tool's own gzip gives 224.8 KB for the module):

| File | Raw | Gzip |
| --- | ---: | ---: |
| `game.wasm` | 557 KB | 227 KB |
| blood-web boot runtime | 32 KB | 12 KB |
| blood-web lazy chunks (host, net, motion) | 48 KB | 17 KB |
| WebGL2 adapter, patched, unminified | 21 KB | 5 KB |
| Audio adapter, unminified | 23 KB | 6 KB |
| `index.html` and styles | 9 KB | 3 KB |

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
