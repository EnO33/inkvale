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

**Status: in progress.**

One zone, 2 villagers, foraging, farming and crafting, 10 quests, friendship, one tool
upgrade, one restored zone, French and English, saves. **Stop for feedback.**

The slice is described in `GAME_DESIGN.md`, "The milestone 1 slice". Order of work, one
pull request each:

| Step | State |
| --- | --- |
| 1. Items, inventory, the game clock and foraging in the simulation; the contextual target | to do |
| 2. Forage plants and props drawn; the action button, notices, the inventory panel | to do |
| 3. Saves of the game: automatic, versioned with migrations, export and import | to do |
| 4. Farming: plots, seeds, watering, growth, harvest | to do |
| 5. Crafting at the workbench; the watering can upgrade; skills | to do |
| 6. Maren and Bram: models, schedules, dialogue, gifts, friendship | to do |
| 7. Ten quests, the journal, the goal with "where to go", and the test that every quest can be finished | to do |
| 8. Restoration: the meadow goes from pencil to ink to paint | to do |
| 9. Polish: the tutorial can be skipped, settings for text size and reduced motion, pictures, documents | to do |

Left for later milestones: sound, tap to walk, a map, colour-blind and contrast modes,
item quality.

## Milestone 2

Fishing, mining, cooking, the house and decorating, 4 zones, 5 villagers. Water needs
a blended pass (ADR 3).

## Milestone 3

Seasons, weather, day and night, collections, generated daily and weekly requests, 8
villagers, the end of the story, then free play.

## Kept up to date

This file and `GAME_DESIGN.md` are revised at every milestone.
