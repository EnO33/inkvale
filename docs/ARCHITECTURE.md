# Architecture

## Packages

Each package is a Blood package under `packages/`. Dependencies point one way only, from
the top of this diagram to the bottom; the compiler enforces it, because a package can
only name what its `package.blood` lists.

```mermaid
graph TD
    app["app: the island, owns effects"]
    ui["ui: stick, keys, HUD and panels"]
    render["render: WebGL2 frames from world state"]
    persistence["persistence: versioned settings and saves"]
    sim["sim: deterministic simulation"]
    i18n["i18n: every text, in every language"]
    content["content: typed game data"]
    web["blood-web (pkg/web)"]

    app --> ui
    app --> render
    app --> persistence
    app --> sim
    app --> web
    ui --> i18n
    ui --> web
    render --> sim
    persistence --> sim
    persistence --> i18n
    sim --> content
    i18n --> content
```

| Package | Capabilities | Role |
| --- | --- | --- |
| `content` | none | The game as typed data: the zone, items, plants, crops, recipes, skills, villagers, quests. Enums with exhaustive `match`es; no behaviour. |
| `sim` | none | The world and its tick. Integers only, no clock, no randomness but the seed (ADR 4). |
| `i18n` | none | Languages and texts; a missing text does not compile (ADR 5). |
| `persistence` | none | Settings and the saved game as versioned JSON text, and how every older version is read. |
| `render` | none | Meshes, shaders, paper and frames as `BWGL` command bytes (ADR 2, ADR 3). |
| `ui` | none | Pure input state machines, the HUD and its panels as blood-web views. |
| `app` | none | The island: frame loop, pacing, camera, acting, saving, settings, the goal's pointer. |
| `site` | `Fs`, `Stdio`, `Env` | Native program that assembles the static site. |
| `tools` | `Process`, `Fs`, `Stdio`, `Env`, `Clock`, `Net`, `Random`, `Scheduler` | Native program: build, verification, browser suites, reference pictures (ADR 6). |

`caps: []` means the compiler refuses any attempt by that package to reach files,
network, clock, randomness or processes. Everything that ships to the browser has no
capabilities.

## Acting on the world

Everything the player does goes through one path in `sim/act.blood`, so the button, the
tests and the test player all do the same thing:

```mermaid
graph LR
    target["World.target(): what is within reach"]
    offer["World.offer(target): what can be done with it"]
    command["Command: what the player chose"]
    apply["World.apply(command)"]
    events["Events: what happened, or a Refusal"]

    target --> offer --> command --> apply --> events
```

- A **target** is a plant, a plot, the workbench, a villager or the easel. What the
  goal points at wins if it is within reach; otherwise the nearest does.
- An **offer** is what the action button would do, or nothing. The app turns it into
  the button's label.
- A **command** is applied to the world and answers with **events** (gained, sown,
  learned, quest finished, restored...) or one **refusal** with its reason. The app
  turns events into notices; nothing in the simulation knows a language.
- **The goal** (`sim/goal.blood`) is computed from the world: the quest to serve, what
  to do for it and where. The HUD's pointer, the beacon and the test that plays the
  game all read it.

## One frame

blood-web calls `inkvale.app.on` with a `Frame` message for every animation frame.

1. **Intent.** The stick (`ui.Pad`) or the keys (`ui.Keys`) give a push right and up the
   screen; the camera turns it into a ground direction; it becomes an integer `Intent`.
2. **Ticks.** `Pace` turns the frame's duration into whole ticks of 1/30 s, at most
   four, and `World.step` runs once per tick: the traveller walks, crops grow, plants
   grow back, villagers stroll to where their schedule puts them.
3. **Pose.** `next_pose` blends the feet between the last two ticks, for the traveller
   and each villager, puts them on the ground and eases their gait.
4. **Camera.** `follow` glides after the character and, unless motion is reduced,
   swings slowly behind it.
5. **Picture.** `Renderer.draw` encodes the three passes (ADR 3) into one command
   buffer and `Cmds.gpu` hands it to the adapter. The first frame also carries the
   meshes and the paper; plants are sent again only when what is ripe changes.
6. **HUD.** The DOM is redrawn only when something it shows changed: the frame-rate
   reading, a press, a notice, the target, the goal's arrow or distance.
7. **Save.** A change is written to local storage with the next frame, and otherwise
   every five seconds and when the page is left (`app/saving.blood`).

The module has no imports, so it cannot read a clock, storage or the browser's language.
blood-web hands it the duration of each frame, the stored settings, the stored game and
the locale as messages. Nothing is written to storage before what is stored has been
read, and never over a save or settings written by a later version of the game.

## Saves

The saved game is one JSON object with a `version`. `persistence/save.blood` writes the
current version and reads every version since the first: each version's fields are read
only from that version on, and an older save gets a stated default for what it lacks (a
save from before quests loads as a painted meadow, which is what it was). Each version
has a stored example in the tests that must keep loading. To change the format: raise
`SAVE_VERSION`, write the new fields, read them behind `if version >= n`, add an
example.

An import replaces the game after keeping the one it replaces, so it can be undone,
also after a reload.

## Input

| Input | Effect |
| --- | --- |
| One finger or the mouse, dragged | A stick appears where it lands; the drag direction is the walk direction, its length the speed. |
| Two fingers | Their midpoint turns the camera, their spread zooms. |
| The action button | Does what is offered for the thing within reach; it is absent when there is nothing to do. |
| W A S D, Z Q S D, up and down arrows | Walk. Both layouts work without a setting. |
| Left and right arrows | Turn the camera. |

Pointer capture is requested on pointer-down, so a finger that slides under a HUD button
keeps walking. The stick itself is drawn by the ink pass, so it is inked like the world.

## The world in numbers

| Thing | Size |
| --- | --- |
| Meadow | 96 m square, 64 by 64 cells of 1.5 m; walkable radius 40 m |
| Ground mesh | 8 192 triangles |
| Trees | 70, of three species, one instanced draw per species |
| Forage plants | 72, of six kinds, two instanced draws per kind (standing and picked) |
| Garden | six plots; each crop stage is a mesh |
| People | the traveller and two villagers, five rigid parts each |
| Time | 30 ticks a second; a day of the valley is 18 000 ticks, ten minutes |

Triangles per frame were about 46 000 per geometry pass in milestone 0 and have not
been counted since.

## Tests

| Layer | What it shows | Where |
| --- | --- | --- |
| Unit tests | each package does what its documentation says | `packages/*/*_tests.blood` |
| Property tests | for random input: neither the traveller nor a villager ever ends in a trunk or outside the zone; the same intents replay to the same world; a crop never loses or skips a stage; friendship never goes down; the goal always leads somewhere inside the zone; any played game saves and loads to the same game; random text is never read as settings or as a save. 8 seeds in `blood test`, 200 in `verify` | tests that take `(seed, mut random: std.Tape)` |
| Content tests | nothing is asked to be made before an earlier quest has taught it; no quest waits on itself or in a circle; a quest that needs a can or a recipe hands it over; no recipe needs what it makes; every villager is somewhere in the clearing at every hour | `packages/content/zone_tests.blood` |
| The test player | walks to where the goal points and does what it says, and nothing else: it finishes all ten quests and paints the meadow, also after throwing its bag away twice, and after skipping the introduction | `packages/sim/quests_tests.blood` |
| Saved examples | a stored save of every version still loads | `packages/persistence/save_tests.blood` |
| Wire parity | our command encoder produces the bytes blood-web's does | `packages/render/gl_tests.blood` |
| Browser suites | the built site in headless Chromium at 390 by 844 with touch: mounts, draws, tests depth, walks, forages, farms, crafts, talks and gives, hands in a quest, inks the meadow, saves and reloads, changes every setting, follows the browser's language, fits the viewport, stays within its script budget, logs no error | `packages/tools/suite.blood`, `suite_play.blood` |
| Size budget | what a first visit downloads, after gzip | `packages/tools/budget.blood` |
