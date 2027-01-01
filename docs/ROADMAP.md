# Roadmap

Milestones are done in order. Each ends with a stop for the owner's test and feedback
where marked.

## Milestone 0: go/no-go prototype

**Status: built and deployed; waiting for the owner's test on an iPhone.**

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

These could not be checked from the development environment and are the owner's test:

- **Safari on a real iPhone.** Everything was run in headless Chromium with software
  WebGL. Safari's WebGL2, its handling of depth textures as framebuffer attachments and
  as samplers, touch behaviour, the safe areas around the notch and the home indicator,
  and the page opened from the home screen are untested.
- **Frame rate on a phone.** Unknown. `docs/PERFORMANCE.md` says what to look at.
- **The look on a phone's screen**: line weight, hatching and grain at real size and
  brightness, at high and at low detail.
- **Touch feel**: the stick's radius and dead zone, the camera's swing, two-finger turn
  and zoom were tuned with a mouse and synthetic touches.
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

One zone, 2 villagers, foraging, farming and crafting, 10 quests, friendship, one tool
upgrade, one restored zone, French and English, saves. **Stop for feedback.**

Planned order:

1. Save format for the world, with versions and migrations; export and import.
2. Interaction: the contextual action, tap to walk, the goal marker with "where to go".
3. Items, the inventory (sortable), foraging in the meadow.
4. Restoration per place: the stage varies across the zone and is animated.
5. Plots, crops and the watering can; the first tool upgrade.
6. Crafting at a workbench.
7. Maren and Bram: schedules, dialogue, gifts, friendship.
8. Ten quests, with the content test that each can be finished.
9. Sound: generated effects and ambience, with separate volumes.
10. Accessibility settings: text size, contrast, reduced motion, colour-blind modes.
11. The tutorial, skippable.

## Milestone 2

Fishing, mining, cooking, the house and decorating, 4 zones, 5 villagers. Water needs
a blended pass (ADR 3).

## Milestone 3

Seasons, weather, day and night, collections, generated daily and weekly requests, 8
villagers, the end of the story, then free play.

## Kept up to date

This file and `GAME_DESIGN.md` are revised at every milestone.
