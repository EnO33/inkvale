# Roadmap

Milestones are done in order. Each ends with a stop for the owner's test and feedback
where marked.

## Milestone 0: go/no-go prototype

**Status: done. The answer is go.** On 2027-01-01 the owner played the deployed build
in Safari on an iPhone and reported everything working at a constant 60 frames per
second (the model was not recorded).

The question: can Blood and blood-web draw a credible 3D world in the hand-drawn look,
in Safari on an iPhone, fast enough?

| Goal | State | How it was checked |
| --- | --- | --- |
| A 3D terrain | done | unit tests on the ground; browser test sees the scene |
| A character that walks | done | simulation tests; a touch drag in the browser test moves it |
| A camera | done | unit tests on follow, swing and zoom |
| Trees | done | 70 trees of three species, swaying; unit tests on placement |
| The ink and watercolour look | done | pictures in `docs/shots/`; judged by eye |
| Depth testing | done | a probe in a real WebGL2 context in the browser test (ADR 2) |
| A frame-rate counter | done | browser test waits for its first reading |
| French and English | done | a text missing in a language does not compile; browser test in both |
| Settings saved | done | browser test reloads and finds them |
| CI: commits, check, lint, tests, build, browser test, budgets | done | runs on every pull request |
| Deployed on GitHub Pages | done | see the repository's deployments |

### Not yet verified

The owner's test covered Safari on one iPhone: the game runs, draws and holds 60 frames
per second there. It did not report on each point below, which stay open until someone
looks:

- **Which settings were tried.** Whether low detail, each drawing stage, the safe areas
  and the page opened from the home screen were looked at is not recorded.
- **Older iPhones.** One device was tried; its model is not recorded.
- **Touch feel**: the stick's radius and dead zone, the camera's swing, two-finger turn
  and zoom were tuned with a mouse and synthetic touches. No complaint was reported.
- **Desktop browsers other than Chromium**, and landscape.
- **A lost WebGL context** (the phone takes the GPU away): the code path exists and is
  unit-tested, but was never triggered in a browser.
- **Browsers older than Safari 16.4**: the module uses WebAssembly SIMD, which Blood
  enables by default, and will not load there. What the page then shows is untested.

### Known limits of the prototype

- The camera can end up inside the crown of a tree; near trees are cut away, with a
  hard edge.
- The edge of the zone is blank paper; there is nothing beyond it.
- No sound, no save of the game itself (only settings), no tutorial beyond one hint.
- The traveller has no face and no idle animation.

## Milestone 1: playable slice

**Status: done.** On 2027-01-01 the owner played the deployed build and reported that
everything works well, then asked for the remaining milestones to be done without a
stop between them. The report did not go through the questions below one by one, and
no frame rate, device or setting was recorded: each open point stays open until
someone says otherwise.

One zone, 2 villagers, foraging, farming and crafting, 10 quests, friendship, one tool
upgrade, one restored zone, French and English, saves. **Stop for feedback.**

The slice is described in `GAME_DESIGN.md`, "The milestone 1 slice".

| Goal | State | How it was checked |
| --- | --- | --- |
| One zone | done | the Meadow: unit and property tests on walking, trees and plants |
| Two villagers | done | Maren and Bram keep a schedule, talk and take gifts: simulation tests; a browser suite talks and gives by touch |
| Foraging | done | six plants that grow back: simulation tests; a browser suite picks by touch |
| Farming | done | six plots, two crops: simulation tests; a browser suite sows, waters and harvests |
| Crafting | done | seven recipes at the workbench: simulation tests; a browser suite makes twine |
| Ten quests | done | a test plays the whole game by following the goal and nothing else, and again after throwing its bag away; content tests check that nothing is asked before it is taught |
| Friendship | done | five steps per villager, a keepsake at the first: simulation tests |
| One tool upgrade | done | the rose on the watering can waters the neighbouring plots: simulation tests |
| One restored zone | done | pencil to ink to paint at the easel, spreading as a wave: a browser suite inks the meadow and sees the picture change; pictures in `docs/shots/` |
| French and English | done | a text missing in a language does not compile; tests on plurals and on what each quest says |
| Saves | done | automatic, five versions each with a stored example that must still load, export and import with a way back: unit and property tests; browser suites reload |
| The goal, with where to go | done | always on screen with an arrow and a distance, and a beacon in the world: unit tests and a browser suite |
| An introduction that can be skipped | done | from the journal: simulation test that the game can still be finished after it |
| Text size, reduced motion, high contrast | done | settings, stored: unit tests; a browser suite sets them, reloads and finds them |

### Not yet verified

Everything above was seen in headless Chromium with software WebGL at an iPhone's
viewport, by tests and in pictures. **None of milestone 1 has been seen in Safari or on
a phone.** In particular:

- **Frame rate on an iPhone with the milestone 1 scene.** The meadow now also draws 72
  plants, the props, the garden, two villagers and a beacon, and the ink pass does one
  more matrix multiply per pixel to place the restoration's wave. On software WebGL
  the page went from about 18 to about 15 frames per second at 1x. What a phone's GPU
  makes of it is unknown.
- **Touch feel of the new controls**: the action button under the thumb, the panels,
  the size of the buttons with larger text.
- **The safe areas** (notch, home indicator) around the goal, the notices and the panels.
- **Export and import of a save in Safari**: the download and the file picker are the
  browser's, and only Chromium's were exercised.
- **Reduced motion taken from the system setting.** The browser's preference is read
  at mount; the test only presses the button.
- **The first minute by hand.** A scripted touch session in Chromium walks straight
  ahead from the start, meets Maren, takes her first request and opens the journal.
  It found that the traveller used to run into the easel just out of her reach, which
  no test had caught; she now stands on the way, and a test keeps her there. Other
  such snags are likely and only show when someone plays.
- **How long the game takes a person.** The test player finishes in about twelve
  minutes without ever hesitating or looking around. Nobody has played it through by
  hand, so the real length is unknown.
- **The French** was written with care for plurals and agreement and is covered by
  tests for the mechanical parts, but has not been read in the game by a French
  speaker other than its author.
- The open points of milestone 0 still stand: older iPhones, landscape, desktop
  browsers other than Chromium, a lost WebGL context.

### Known limits of the slice

- **No sound.** The brief asks for audio feedback and separate volumes; none exists yet.
- **No map, no tap-to-walk, no colour-blind mode.** The goal's arrow and beacon stand in
  for a map while there is one zone.
- **Nothing to do after the last quest** except forage, farm, craft and give gifts.
  Generated daily requests are milestone 3.
- **Villagers have no faces** and no animation beyond walking; they are told apart by
  build, hat or hair, and colour.
- **The bag has no limit**, and nothing can be dropped or sold; there is no money.
- **At most four notices** show at once; skipping the introduction produces more and
  the oldest are not shown.
- The camera can still end up inside the crown of a tree, and the edge of the zone is
  still blank paper.

### Questions for the owner

1. Does it still hold 60 frames per second, with high graphics, during and after a
   restoration?
2. Is the pace right: a day of ten minutes, radishes in under three, the whole slice
   in one or two sittings?
3. Are the goal line and the beacon enough to never wonder where to go, or too much?
4. Pencil as the starting look: readable enough on a phone in daylight?
5. Do Maren and Bram sound like two different people, in French?

## Milestone 2

**Status: in progress.**

Fishing, mining, cooking, the house and decorating, 4 zones, 5 villagers.

The slice is described in `GAME_DESIGN.md`, "The milestone 2 slice". Order of work, one
pull request each:

| Step | State |
| --- | --- |
| 1. Several places: travel between them, each with its own stage, plants and easel; the map; saves | done |
| 2. Hollow, the village: its ground and props, the traveller's house as a ruin, Sidonie | done |
| 3. Water, Mill Brook, fishing, Tomas | done |
| 4. Quarry Ridge, mining, Ilse, tool ranks | done |
| 5. Cooking at the stove | done |
| 6. The house repaired; furniture made and placed, with undo | done |
| 7. The story of milestone 2: quests across the four places, each place restored; the test player finishes it | done, with each step above |
| 8. Sound: effects made by code, separate volumes | done |
| 9. Colour-blind help; pictures, documents, measurements | to do |

## Milestone 3

Seasons, weather, day and night, collections, generated daily and weekly requests, 8
villagers, the end of the story, then free play.

## Kept up to date

This file and `GAME_DESIGN.md` are revised at every milestone.
