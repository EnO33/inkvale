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

**Status: built.** The owner asked for milestones 2 and 3 to be done without a stop
between them. They played the deployed game during milestone 3 and reported two
things, both about the first minutes and both since addressed there: the start was
not understood, and a conversation needed a press per line. They said nothing of the
points below, which therefore still stand.

Fishing, mining, cooking, the house and decorating, 4 zones, 5 villagers. The slice is
described in `GAME_DESIGN.md`, "The milestone 2 slice".

| Goal | State | How it was checked |
| --- | --- | --- |
| Four places | done | the Meadow, Hollow, Mill Brook, Quarry Ridge, joined by signposts that open when a place is inked: content tests on the ways, simulation and property tests on travel, a browser suite that goes there and back |
| A map | done | lists the places, their stage, where the traveller and the goal are: unit tests, the browser suite reads it |
| Five villagers | done | Sidonie, Tomas and Ilse join Maren and Bram, each with a home place, a day, tastes, keepsakes, lines and quests in both languages: content and simulation tests |
| Fishing | done | a pond, nine shoals, cast, bite, pull: unit and property tests; a browser suite lands a minnow by touch |
| Mining | done | thirty rocks of four kinds: unit and property tests; a browser suite opens a rock in two taps |
| Tool ranks | done | the long rod reaches the deep water, the tempered pick carries a strike into the next rock, besides the can's rose: simulation tests |
| Cooking | done | a stove, six dishes: simulation and content tests; a browser suite makes tea |
| The house and decorating | done | repaired by a quest; six kinds of furniture placed in a yard, taken back, undone: unit and property tests; a browser suite places and undoes |
| Every place restored | done | each has its easel and its costs; the ink and paint of each use what grows in places open by then (content test) |
| The story can be finished | done | the test player follows the goal alone through all 32 quests and paints the four places, in about 42 minutes of play |
| Sound | done | 23 effects and a wind, made by code, two volumes: unit tests on the samples and the mixer; the browser suite sees a press send something to the audio adapter |
| Help with colours | done | a setting for red-green blindness: the browser suite sees the coat's red change |
| Saves | done | game saves at version 9 and settings at version 4, every earlier version still read, each with a stored example |

### Not yet verified

Everything above was seen in headless Chromium with software WebGL at an iPhone's
viewport. **None of milestone 2 has been seen in Safari, on a phone, or by a person.**

- **Frame rate on an iPhone.** Each place draws about as much as the Meadow, plus water
  at Mill Brook; software WebGL still reports about 15 frames per second at 1x, as at
  the end of milestone 1. What a phone does is unknown.
- **The hitch on arriving in a place.** Its ground, props, trees and plants are sent to
  the GPU in one frame (the ground alone is 0.6 to 1.1 MB of vertices). On software WebGL it passes unnoticed behind
  the page turn; on a phone it has not been seen.
- **How anything sounds.** Nobody has listened. Whether iOS lets the first sound play
  on the first touch, as the adapter intends, is untested.
- **The bite by thumb.** A bite lasts a little over a second. Whether that is
  comfortable, and whether the float's dip is readable on a small screen, is untested.
- **The help with colours** is a general red-green aid built from a published
  approximation. No colour-blind person has looked at it.
- **Length and pace for a person.** The test player needs about 42 minutes for
  everything, walking straight to each goal. How long a person takes, and whether the
  trips between places feel like a walk or a chore, is not known.
- **The French** of three new villagers and 22 new quests was written with care and is
  covered by tests for what is mechanical (agreement, elision, plurals). Nobody else
  has read it.
- The open points of milestones 0 and 1 still stand.

### Known limits

- **Villagers stay in their own place.** Nobody visits anybody.
- **The pond is round**, nothing can be seen through water, and only Mill Brook has any.
- **Furniture** stands on fifteen fixed stones in front of the house, facing one way.
  The house cannot be entered.
- **No music**, and effects have no variation: the same pick always sounds the same.
- **The bag still has no limit**; there is still no money and nothing to sell.
- **After the last quest** there is still only free play without generated requests:
  those are milestone 3.
- **The game module is 191 KB** gzipped of a 220 KB budget. Milestone 3 will not fit
  without either raising the budget on purpose or finding what to trim; where the
  weight sits has not been measured.

## Milestone 3

**Status: built.** Nothing of it has been seen on a device or played through by a
person, except the two points the owner reported and that steps 8 and 9 answer.

Seasons, weather, day and night, collections, generated requests, 8 villagers, the end
of the story, then free play. The slice is described in `GAME_DESIGN.md`, "The
milestone 3 slice".

| Step | State | How it was checked |
| --- | --- | --- |
| 1. Day and night | done | the light of the hour, shadows that turn and fade at the handover, stars, a moon, a clock: unit tests on the light (never jumps, never below the horizon); the browser suite reads the clock |
| 2. Weather | done | clear, rain, mist, snow in winter, the same days in every game; rain waters the garden and hurries the fish: content and simulation tests; pictures |
| 3. Seasons | done | four of four days; each repaints what grows and has a plant and a fish of its own: content tests that nothing the story needs keeps to a season; simulation tests; pictures |
| 4. The Old Orchard and Pell | done | a fifth place, a grove of twelve fruit trees, six quests: content, simulation and save tests; a browser suite picks an apple |
| 5a. Corvina and the inn | done | five quests; the inn is drawn open and gives the dish of the day: simulation and render tests; a browser suite |
| 5b. Old Wren, the bell, the end | done | five quests; the last asks for every place painted; an ending, then free play; the bell strikes the hours: simulation and app tests; a browser suite plays the ending |
| 6. The sketchbook | done | every item ever gained, page by page, with villagers met and places painted: unit and property tests; save version 10; a browser suite |
| 7. Errands | done | one made each day and one each season out of what is within reach: a property test over random states that none is out of reach; the test player runs a week of them; save version 11; a browser suite |
| 8. A conversation goes on in its own window | done | from the owner's test: one Continue button while there is more to hear: a property test that it always ends; a browser suite |
| 9. A tutorial | done | from the owner's test: eleven lessons read off the game, skippable, with a setting: app tests through the whole introduction; two browser suites; settings version 5 |
| 10. Pictures, documents, measurements, budgets | done | this file, `GAME_DESIGN.md`, `ARCHITECTURE.md`, `ART_DIRECTION.md`, `PERFORMANCE.md`, `BLOOD_NOTES.md`, ADR 9 and 10 |

In numbers: 5 places, 8 villagers, 48 quests, 53 items, 26 recipes, 6 skills, 24
sounds; 462 tests; 19 browser suites. The test player finishes the story in 124,737
ticks, about 69 minutes of play, on the eighth day of the valley, with 38 of the 53
items in its sketchbook.

### Not yet verified

Everything above was seen in headless Chromium with software WebGL at an iPhone's
viewport. **None of milestone 3 has been seen in Safari or on a phone.**

- **Whether the tutorial is understood.** It was written because a person did not
  understand the start. Whether a person who has never seen the game now does is
  the one thing only a person can say.
- **Frame rate on an iPhone** with the new ink pass: it now also tints washes by the
  hour, repaints by the season, and draws stars, rain, mist or snow. Script time is
  unchanged (0.5 to 0.6 ms a frame); the GPU's share has not been measured anywhere
  but in software, which still reports 10 to 15 frames per second at 1x.
- **Night.** It is meant to be darker and bluer without hiding anything. Whether a
  phone in daylight shows enough of it has not been seen.
- **How rain, snow and the bell sound.** Nobody has listened to any sound of the game.
- **The rhythm of the year.** A season is forty minutes of play. Whether that is a
  pleasure or a blur, and whether a player notices what each season alone gives,
  is not known.
- **Errands over weeks.** They are proven to be possible, not to be interesting: one
  set of lines for every villager, and a list of things to ask for that is short
  early in the game.
- **The French** of three villagers, 16 quests, the tutorial, the errands and the
  ending. Nothing a villager says assumes the traveller's gender, by rule and by
  reading; nobody else has read it.
- The open points of milestones 0, 1 and 2 still stand.

### Known limits

- **Under the grove's trees the traveller can be hidden** by a crown, as behind any
  tree; in rows of trees it happens more often. Nothing is drawn through anything.
- **Villagers still stay in their own place**; nobody comes to the open inn but the
  traveller.
- **Weather is the same in every place**, and is a matter of the whole day.
- **Winter is white everywhere**, including under trees and on Quarry Ridge's rock.
- **The sketchbook lists names**, not drawings.
- **Errands are worded the same by everyone.**
- **The tutorial covers the first three quests**: walking, the goal, talking,
  gathering, making. Farming, fishing, mining, cooking, furnishing and restoring are
  taught by the villagers who ask for them, in their own words, as before.
- **Still no music, no money, no limit to the bag, no way into the house.**

### Planned in `GAME_DESIGN.md` and not built

The design document is the plan; these parts of it were not built in milestones 0
to 3, and are said here so that the plan is not read as a description.

- **A decorating skill**, and levels that unlock more than the three of each skill.
- **Quality** of items; only rarity exists.
- **Villager stories unlocked by friendship.** Quests wait for other quests;
  friendship brings keepsakes, not chapters.
- **The story of who drew the valley.** The villagers speak of the fading; nobody
  says who held the pencil.
- **A house that grows**, rooms, placing on walls.
- **Weekly requests**: there is a daily errand and a seasonal one, no weekly one.
- **Restored places that give back** beyond opening ways: painted ground does not
  grow better crops.

## After milestone 3: what the owner asked for next

The brief ends at milestone 3. The owner then played the game and asked for the
following, which was done in this order.

| Step | State | How it was checked |
| --- | --- | --- |
| The goal leads only to what is there | done | it led to twigs already gathered: simulation and property tests; what a place left behind still has is known from afar |
| A new game from the settings | done | keeps the game in play, which can be brought back, also after a reload (that way back had been written and never read): app tests; the tutorial's browser suite |
| Materials and a rim of light | done | roughness and metal per outline group, a highlight in two bands; the lit side of silhouettes: pictures |
| Water that mirrors | done | a mirrored pass at half size where there is a pond: render tests; pictures |
| Light in the air | done | a quarter-size pass, rays through the trees when looking into a low sun: render tests; pictures |
| What flies off | done | chips, leaves, drops, dust, rings on water, thrown by what is done: app and render tests; a picture from the mining suite |
| More to look at | done | ground cover, eyes, richer trees and buildings: render tests with a count of triangles; pictures |
| Far less gathering | done | the owner found "A home, not a house" tedious and the game a twig-picking simulator: a pile gives a plank's worth, the quest asks for a rug and a flower pot, not more stools; a test player's pickings of twigs go from 82 to 14 (a test holds it) |

The owner asked for "PBR materials"; what was agreed and built keeps the drawn
look: the physics of a highlight, cut into a drawing's two bands.

### Not yet verified

- **Frame rate on a phone.** This is the step most likely to cost frames: up to
  twice the triangles, one more pass at Mill Brook, a small pass when looking into
  a low sun, more work per pixel in both fragment shaders. On the software renderer
  the Meadow draws 15 frames in three seconds where it drew 17 or 18. "Low"
  graphics leave out the mirror, the light in the air and the ground cover.
- **Whether the rays, the rim and the mirror look right on a real screen**, in
  motion: they were judged from still pictures.
- **Sparks in motion**: how long they last and how far they fly was set by
  reading numbers and one still picture.

## Kept up to date

This file and `GAME_DESIGN.md` are revised at every milestone.
