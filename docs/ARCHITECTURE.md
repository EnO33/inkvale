# Architecture

## Packages

Each package is a Blood package under `packages/`. Dependencies point one way only, from
the top of this diagram to the bottom; the compiler enforces it, because a package can
only name what its `package.blood` lists.

```mermaid
graph TD
    app["app: the island, owns effects"]
    ui["ui: stick, keys, HUD"]
    render["render: WebGL2 frames from world state"]
    persistence["persistence: versioned settings"]
    sim["sim: deterministic simulation"]
    content["content: typed zone data"]
    i18n["i18n: every text, in every language"]
    web["blood-web (pkg/web)"]

    app --> ui
    app --> render
    app --> persistence
    app --> sim
    app --> web
    ui --> i18n
    ui --> web
    render --> sim
    render --> content
    persistence --> i18n
    sim --> content
```

| Package | Capabilities | Role |
| --- | --- | --- |
| `content` | none | Typed descriptions of zones and species, with a validator. No behaviour. |
| `sim` | none | The world and its tick. Integers only, no clock, no randomness but the seed (ADR 4). |
| `i18n` | none | Languages and texts; a missing text does not compile (ADR 5). |
| `persistence` | none | The settings as versioned JSON text, and how older versions are read. |
| `render` | none | Meshes, shaders, paper and frames as `BWGL` command bytes (ADR 2, ADR 3). |
| `ui` | none | Pure input state machines and the HUD as blood-web views. |
| `app` | none | The island: frame loop, pacing, camera follow, settings, language. |
| `site` | `Fs`, `Stdio`, `Env` | Native program that assembles the static site. |
| `tools` | `Process`, `Fs`, `Stdio`, `Env`, `Clock`, `Net`, `Random`, `Scheduler` | Native program: build, verification, browser test (ADR 6). |

`caps: []` means the compiler refuses any attempt by that package to reach files,
network, clock, randomness or processes. Everything that ships to the browser has no
capabilities.

## One frame

blood-web calls `inkvale.app.on` with a `Frame` message for every animation frame.

1. **Intent.** The stick (`ui.Pad`) or the keys (`ui.Keys`) give a push right and up the
   screen; the camera turns it into a ground direction; it becomes an integer `Intent`.
2. **Ticks.** `Pace` turns the frame's duration into whole ticks of 1/30 s, at most
   four, and `World.step` runs once per tick. The player's state before the latest tick
   is kept.
3. **Pose.** `next_pose` blends the feet between the last two ticks, puts them on the
   ground, turns the character towards where it heads and eases its gait.
4. **Camera.** `follow` glides after the character and swings slowly behind it.
5. **Picture.** `Renderer.draw` encodes the three passes (ADR 3) into one command
   buffer, about 2 KB once the world is uploaded, and `Cmds.gpu` hands it to the
   adapter. The first frame also carries the meshes and the paper, about 1.6 MB.
6. **HUD.** The DOM is redrawn only when something it shows changed: the frame-rate
   reading (at most twice a second), a button press, the first step.

The module has no imports, so it cannot read a clock, storage or the browser's language.
blood-web hands it the duration of each frame, the stored settings and the locale as
messages; nothing is written to storage before the stored settings have been read, and
never over settings written by a later version.

## Input

| Input | Effect |
| --- | --- |
| One finger or the mouse, dragged | A stick appears where it lands; the drag direction is the walk direction, its length the speed. |
| Two fingers | Their midpoint turns the camera, their spread zooms. |
| W A S D, Z Q S D, up and down arrows | Walk. Both layouts work without a setting. |
| Left and right arrows | Turn the camera. |

Pointer capture is requested on pointer-down, so a finger that slides under a HUD button
keeps walking. The stick itself is drawn by the ink pass, so it is inked like the world.

## The world in numbers

| Thing | Size |
| --- | --- |
| Meadow | 96 m square, 64 by 64 cells of 1.5 m; walkable radius 40 m |
| Ground mesh | 8 192 triangles |
| Trees | 70, of three species; 177 to 776 triangles each, one instanced draw per species |
| Figure | 618 triangles in five rigid parts |
| Triangles per frame | about 46 000 per pass, two passes |

## Tests

| Layer | What it shows | Where |
| --- | --- | --- |
| Unit tests | each package does what its documentation says | `packages/*/*_tests.blood` |
| Property tests | for random input: walks never end in a trunk or outside the zone; the same intents replay to the same world; the ground is continuous; random text is never read as settings. 8 seeds in `blood test`, 200 in `verify` | tests that take `(seed, mut random: std.Tape)` |
| Wire parity | our command encoder produces the bytes blood-web's does | `packages/render/gl_tests.blood` |
| Browser test | the built site mounts, draws, tests depth, walks by touch, saves and restores settings, follows the browser's language, fits a 390 by 844 viewport, stays within its script budget, logs no error | `packages/tools/suite.blood` |
| Size budget | what a first visit downloads, after gzip | `packages/tools/budget.blood` |

Content validation ("no quest that cannot be finished") starts in milestone 1, when
there are quests; for now `Zone.problems` checks that a zone can be built.
