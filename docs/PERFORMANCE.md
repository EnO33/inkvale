# Performance

The target is 60 frames per second on an iPhone, 30 at the least, and a fast first load.
Numbers here are measurements, each with where it was taken. The one device result is
the owner's report of the milestone 0 build.

## Budgets enforced by CI

| Budget | Limit | Now | Where |
| --- | ---: | ---: | --- |
| Game module, gzip | 160 KB | 88.1 KB | `tools budget` |
| Scripts, gzip | 45 KB | 34.1 KB | `tools budget` |
| Styles, gzip | 4 KB | 0.9 KB | `tools budget` |
| Script time per steady frame | 4 ms | 0.4 ms | browser test, DevTools `ScriptDuration` |

Script time is everything the page's main thread runs for a frame: blood-web's runtime,
the island (simulation ticks, pose, camera, encoding the frame) and the adapter replaying
about 2 KB of commands. It was measured in headless Chromium on a 4-core cloud VM. It
does not include the GPU's work.

## What a first visit downloads

Measured on the built site, 2027-01-01:

| File | Raw | Gzip |
| --- | ---: | ---: |
| `game.wasm` | 203 KB | 88 KB |
| blood-web boot runtime | 32 KB | 12 KB |
| blood-web lazy chunks (host, net, motion) | 48 KB | 17 KB |
| WebGL2 adapter, patched, unminified | 21 KB | 5 KB |
| `index.html` and styles | 3 KB | 2 KB |

The first frame then uploads 1.6 MB generated in the module: 1.1 MB of ground vertices,
0.3 MB of paper texture, the tree and figure meshes and the shaders.

## Frame rate

| Where | Target | Frames per second |
| --- | --- | ---: |
| Headless Chromium, SwiftShader (software WebGL), 390 by 844 at 1x | 390 by 844 | about 18 |
| Same, at 3x with high detail | 780 by 1688 | about 10 |
| iPhone, Safari, milestone 0 build (owner's report, 2027-01-01; model and settings not recorded) | | a constant 60 |

Software WebGL pays for every pixel of the ink pass on the processor, so these are a
floor for the pipeline and say nothing about a phone's GPU. The browser test does not
assert a frame rate for that reason.

## What to look at on an iPhone

The milestone 0 build held 60 frames per second on the owner's iPhone. Each milestone
adds things to draw, so the same look is worth repeating. The frame-rate counter is at
the top left of the game.

1. With **Graphics: high** (the default), standing still and then walking among trees.
2. With **Graphics: low**.
3. In each of the three drawing stages.

High detail draws at 2 pixels per CSS pixel with a 2048-pixel shadow map and eight
outline directions; low at 1.25 with 1024 and four. If high does not hold 60, the first
things to try are a 1.5x target and a smaller shadow map; the ink pass reads 20 texels
per pixel of geometry at high detail and 12 at low.
