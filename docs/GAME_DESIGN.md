# Game design

Inkvale is a cosy life game in the genre of long-running valley and village games. Its
world, characters, names, visuals and texts are original.

This document is the plan. What exists today is in [the roadmap](ROADMAP.md).

## The world

Inkvale is a valley that was drawn. Long ago someone sketched it, inked it and painted
it, and it lived. Then came the Fading: colour drained out, ink lifted, and most of the
valley is now faint pencil on bare paper. The people are still there, going through
their days in grey.

The player is **the traveller**, who arrives with an empty sketchbook and the one thing
the valley lost: the habit of looking closely. Helping someone, growing something,
making something or mending a place puts a little of the drawing back. Pencil becomes
ink; ink becomes paint.

### Restoration

Every place has a stage: **pencil, ink, paint**.

- A place moves up a stage when the player completes what it asks for: materials
  brought, a villager helped, something built.
- The change is seen: lines darken, then colour washes in from where the player
  stands.
- Restored places give back: painted ground grows better crops, an inked bridge can be
  crossed, a painted workshop offers new recipes.

Nothing ever fades again. There is no decay and no penalty for being away.

## The five-minute loop

A session of five minutes always ends with something visibly different.

1. Look at today's request on the HUD (it says where to go).
2. Gather or tend on the way: forage, water, fish, mine.
3. Make something: cook, craft.
4. Give it, place it, or spend it on a restoration.
5. See the change: a level, a friendship step, a new recipe, a place inked or painted.

Longer sessions chain loops towards a villager's story or a zone's restoration.

## Activities and skills

Each activity has a skill with levels. Every level unlocks something concrete; none is
only a number.

| Activity | Examples of what levels unlock |
| --- | --- |
| Foraging | New plants become visible; rare finds marked on the map; double picks |
| Farming | More crops; watering several plots at once; crops that regrow |
| Fishing | New waters; seeing fish shadows; a steadier line |
| Mining | Harder rock; seeing veins; carrying more |
| Cooking | Recipes; dishes that villagers love; cooking in batches |
| Crafting | Tools, furniture, building parts; salvaging |
| Decorating | Placing on slopes and walls; dyes; bigger rooms |

## Tools and items

- **Tools have ranks**, and a rank is a new ability, not only a bigger number: the
  watering can learns to water a row, the sickle to sweep an arc, the pick to follow a
  vein.
- **Items have a rarity and a quality.** Quality comes from how something was grown or
  caught and changes what it is worth as a gift or an ingredient.
- **The inventory** can be sorted, and nothing is destroyed without an undo.

## Villagers

At least eight in the end, each with a personality, a daily schedule, likes and
dislikes, gifts, friendship levels, a story in several chapters and rewards. Working
names; each must be recognisable by silhouette (see the art direction).

| Milestone | Villager | Role | Silhouette |
| --- | --- | --- | --- |
| 1 | Maren Quill | Mapmaker who is redrawing the valley from memory | Tall, map tube across the back |
| 1 | Bram Oatley | Seed keeper with a failing garden | Broad, apron, wheelbarrow |
| 2 | Sidonie Vask | Dyer who makes pigment | Headscarf, apron, hands blue to the wrist |
| 2 | Tomas Reed | Fisher who will not go back on the water | Lanky, wide hat, rod across the back, waders |
| 2 | Ilse Harrow | Toolmaker | Square, leather apron, red band, hammer at the hip |
| 3 | Pell | Keeper of the orchard and its bees | Small, wide white hat with a veil, a pannier on the back |
| 3 | Corvina Ash | Keeper of the inn | Tall and straight, a shawl wide over the shoulders, hair piled high |
| 3 | Old Wren | Bell-ringer who remembers every colour | The smallest, stooped in a cloak to the ground, pointed hood, a stick |

Friendship grows by talking, by gifts a villager likes and by their requests. It never
drops.

## Quests

- **The main story**: why the valley faded and who drew it, told zone by zone.
- **Villager stories**: each villager's chapters, unlocked by friendship.
- **Errands**: one made each day and one each season, out of what the player can get
  hold of at that moment (see "The milestone 3 slice").

A content test will prove that every quest can be finished with what the game gives.

## The valley

| Zone | Milestone | What it offers |
| --- | --- | --- |
| The Meadow | 0, 1 | Foraging, first plots, the first restoration |
| Hollow, the village | 2 | Villagers, the player's house, the stove |
| Mill Brook | 2 | Fishing, the mill |
| Quarry Ridge | 2 | Mining, the forge |
| The Old Orchard | 3 | Fruit, the bees, the bell |

The player's house grows and is furnished; the village changes as places are restored.

## The long game

Collections, an illustrated sketchbook that fills with everything found and everyone
met, seasons with their own plants and fish, and goals without an end after the story.

## The milestone 1 slice

The first playable slice happens in the Meadow, which starts as a pencil sketch.

**Time.** A day of the valley lasts 10 minutes of play. Nothing is lost when the game
is closed: time only passes while it is open.

**Places.** Around the clearing where the traveller arrives: Maren's easel, a workbench
and six garden plots. Forage plants grow all over the meadow.

**Items.**

| Kind | Items |
| --- | --- |
| Foraged | Twig, pebble, reed, bramble berry, meadow mint, sunbell |
| Seeds and crops | Radish seed, pea seed; radish, peas |
| Made at the workbench | Twine, bramble ink, three pigments (sunbell yellow, mint green, berry red), a posy, a rose for the watering can |

**Recipes.**

| Result | Needs |
| --- | --- |
| Twine | 2 reeds |
| Bramble ink | 2 berries, 1 twig |
| Sunbell yellow, mint green, berry red | 3 sunbells, 3 mint, 3 berries |
| Posy | 3 sunbells, 1 twine |
| Can rose | 3 pebbles, 1 twine |

**Foraging.** A plant gives its item when picked and grows back after a day. A
pile of twigs gives three, which is a plank; a stand of reeds two, which is a
length of twine; a fruit tree two fruit; everything else one. No quest asks for
more of a gathered thing than four pickings give, and a player who only follows
the goal picks no plant more than twenty times in the whole story (tests hold
both): before that was so, they picked piles of twigs 82 times, and the owner
said the game was turning into a twig-picking simulator.

**Farming.** A seed goes into a plot; a watered crop grows a stage every two hours of
the valley (radish, three stages) or three (peas, four stages); each stage needs
watering once. A ripe crop is harvested by hand. A radish is ready in under three
minutes of play.

**The tool upgrade.** The watering can starts plain: one plot at a time. Fitted with a
rose, it waters the plot and its neighbours.

**Skills.** Foraging, farming and crafting each gain experience from their own actions.
Levels give bonuses and never lock a quest: a second berry from a bramble, plants that
grow back sooner; crops that grow faster, a bigger harvest; twine by the pair.

**Villagers.** Maren Quill and Bram Oatley each keep a daily schedule between a few
places, talk, take gifts (each has things they love, like and dislike), and grow
friendlier in five steps. Friendship never drops.

**Quests.** Ten, each given by a villager and finished by talking to them once its
conditions hold.

| Quest | Giver | What it asks | What it gives |
| --- | --- | --- | --- |
| First lines | Maren | Meet Maren | Friendship |
| What the meadow gives | Maren | Bring 3 twigs and 2 reeds | The twine recipe |
| A steady hand | Maren | Craft a length of twine | The ink recipe |
| Ink for the survey | Maren | Ink the meadow at the easel (2 bramble inks) | The meadow is inked; the pigment recipes |
| Colour returns | Maren | Paint the meadow at the easel (one of each pigment) | The meadow is painted |
| A posy for the desk | Maren | Give Maren a posy | Friendship |
| Seeds that remember | Bram | Plant 3 radish seeds (he gives them, with a watering can) | Friendship |
| Water, every morning | Bram | Bring 2 radishes | Pea seeds |
| A better can | Bram | Fit the watering can with a rose | Friendship |
| Peas for the pot | Bram | Bring 3 servings of peas | Friendship |

Talking to a quest's giver finishes it if what it asks is there, recalls it if not,
and otherwise begins the next one they have. Maren's quests and Bram's run side by
side; only the rose for the can needs both (Maren teaches the twine it takes).

**No dead end.** What a quest hands over to be done with (the can, the seeds) is handed
over again if the traveller no longer has it and cannot get it any other way.

**The goal.** The game always knows the next useful thing to do and where: hand in what
is ready, else work on the quest under way (gather, make, sow, water, wait, harvest,
restore), else go and be given the next one. It is shown at all times as a line with an
arrow and a distance, and as a beacon floating over the place. The journal lists the
quests under way, with what each asks and how much of it is in the bag, and those
finished.

**The introduction.** The first three quests teach walking up to someone, foraging and
the workbench. A returning player can skip them from the journal: they count as done
and give their rewards.

**Restoration.** The meadow is one place with a stage. Inking and painting it happen at
the easel and spread outwards from it across the whole meadow, at walking pace, so the
traveller watches the ink and then the colour arrive.

**Comfort.** Text in three sizes, reduced motion (no wind, no camera swing, nothing
pulsing; it follows the system's setting until chosen), and a high-contrast HUD.

**Length.** A player who only follows the goal finishes the ten quests in about twelve
minutes of play, a little over one day of the valley. That was measured once, on
2027-01-01, with the test that plays the game this way; the test itself only requires
the game to be finished within eight days of the valley. How long a person takes is
not known yet.

## The milestone 2 slice

The valley opens up: three more places, three more people, four more things to do.

**Places.** Each place is its own page of the sketchbook, with its own ground, plants,
easel and stage. Signposts lead from one to the next; walking up to one and pressing
the action turns the page. Hollow is the hub: the Meadow, Mill Brook and Quarry Ridge
all open onto it. A signpost can be followed once the place it stands in is inked.

| Place | What is there |
| --- | --- |
| The Meadow | As in milestone 1 |
| Hollow | The traveller's house, a ruin at first; the stove; Sidonie's drying racks |
| Mill Brook | A pond to fish in, the old mill, Tomas |
| Quarry Ridge | Rock to mine, Ilse's forge |

**The map** shows the four places, the stage of each, where the traveller is and where
the goal is.

**Fishing.** At the water's edge, near a fish's shadow: cast, wait for the float to
dip, pull in time. A fish that gets away costs nothing. What bites depends on the
place, the hour and the rod.

**Mining.** Rocks take a few strikes of the pick and give stone, clay, ore or, rarely,
a crystal. They fill in again after a few days.

**Tool ranks.** Each tool has a second rank that is a new ability: the can waters its
neighbours (milestone 1), the long rod reaches the deep water and its fish, the
tempered pick follows a vein into the next rock. Ilse makes them.

**Cooking.** At the stove, from crops, fish and foraged things. Dishes are the gifts
villagers love most.

**The house.** Repaired with planks and stone, then furnished: furniture is made at the
workbench and placed on the floor around the house, moved or taken back at will.
Nothing placed is ever lost.

**Villagers.** Sidonie Vask the dyer in Hollow, Tomas Reed the fisher at Mill Brook,
Ilse Harrow the toolmaker at Quarry Ridge, each with a day, tastes, a keepsake per
step of friendship and quests of their own.

**Quests and restoration.** The story goes on place by place: each is reached, inked
and painted in turn, with what its own activity gives. The test player must still
finish everything by following the goal alone.

**Sound.** Every effect is made by code: a tick for a button, a rustle for a pick, a
chime for a quest. Effects and ambience have separate volumes, and sound can be off.

**As built.**

| What | Content |
| --- | --- |
| Places | The Meadow (workbench, garden); Hollow (workbench, stove, the house and its yard, woad); Mill Brook (the pond, the mill); Quarry Ridge (rocks, the forge). The Meadow opens onto Hollow once inked; Hollow onto the other two once inked |
| Villagers | Sidonie (Hollow), Tomas (Mill Brook), Ilse (Quarry Ridge) |
| Fish | Minnow and brook trout near the bank; mirror carp, and trout, in the deep water |
| Rocks | Stone and clay (2 strikes), copper (3), quartz (4); whole again after 36 hours |
| Tools | Reed rod, then long rod (2 copper, a plank, twine); pick, then tempered pick (3 copper, a quartz) |
| Recipes at the workbench | Woad blue (3 woad), quarry ochre (2 clay), a plank (3 twigs, which is one pile), stool, table, shelf, flower pot, rug, lantern |
| Dishes at the stove | Mint tea, bramble jam, radish salad, pea soup, grilled trout, carp stew |
| Skills | Fishing (a longer bite, shoals back sooner), mining (a strike fewer, more stone and clay), cooking (by the pair) |
| Restoration | Hollow: 3 inks; 2 blues, a yellow, a red. Mill Brook: 3 inks; 2 blues, 2 greens. Quarry Ridge: 3 inks; 2 ochres, a red, a green |
| Quests | 22 more: four or five per new villager leading to their place inked and painted, three for cooking, three for the house, one for the carp |

A test player who only follows the goal finishes all 32 quests and paints the four
places in about 42 minutes of play, a little over four days of the valley (measured
once, on 2027-01-01).

## The milestone 3 slice

Milestone 3 is the rest of the year and the rest of the valley. The roadmap lists how
each part was checked, and what of this document's plan was not built.

**The hours.** The sun crosses the sky from six to eight in the evening, the moon
through the night; shadows turn with them. Nothing waits for an hour and nothing is
closed at night: the clock is there to be looked at.

**The weather.** Each day is clear, rainy or misty, the same days in every game. Rain
waters the garden and halves the wait for a bite; mist only changes the view. In
winter the rain is snow, which waters nothing. No weather takes anything away.

**The seasons.** Four seasons of four days each (forty minutes of play), beginning
in spring. Each repaints what grows, and each has a wild plant and a fish that are
only there then: wild garlic and spring dace, chamomile and sun perch, chestnuts
and amber tench, rosehips and ice pike. They are for gifts and, later, for the
sketchbook. Nothing a quest asks for, a recipe uses or a place costs keeps to one
season, so the story can be played through at any time of year.

**The Old Orchard.** The fifth place, reached from Mill Brook once the brook is
inked: twelve fruit trees in three rows, apples and pears by turns, and Pell, who
keeps them and their bees. Fruit is picked from under the tree like any wild plant
and hangs again a day later; a tree is a trunk to walk round.

| Quest | Asks | Gives |
| --- | --- | --- |
| Under the old trees | meet Pell | friendship |
| Two hands short | 4 apples, 2 pears | friendship |
| Crates for the harvest | 2 crates (taught at the start) | 4 apples |
| A sweet tooth | a baked apple (taught at the start) | the recipe for pear compote |
| Every branch in its place | ink the orchard | friendship |
| The colours of the orchard | paint the orchard | friendship |

A crate is also a piece of furniture for the yard.

**The inn.** The Blotted Page stands boarded up in Hollow until Corvina Ash, who
kept it, has what an inn needs. Her quests ask for what the other villagers taught:
soup from the gardener's peas, mulled juice from the orchard's apples, a lantern, and
a first supper of three dishes. When the last is done the boards come off, the
windows are lit and the sign is out; from then on the first talk of each day with
Corvina brings the dish of the day, each dish in turn. It is a reason to drop by,
and nothing is lost by not doing so.

| Quest | Asks | Gives |
| --- | --- | --- |
| A cold hearth | meet Corvina (after Hollow is painted) | friendship |
| A pot on the fire | 2 bowls of pea soup | friendship |
| Something to drink | 2 mugs of mulled apple juice (taught at the start) | friendship |
| A light in the window | a lantern | 2 mugs of mulled apple juice |
| Open house | a grilled trout, a radish salad, a baked apple | the inn opens |

**The bell and the end.** The valley's bell fell the day the colours went; its frame
stands empty at the edge of the orchard, with Old Wren, who rang it for sixty years.
Wren's quests hang it again, and the last one is the end of the story: it is offered
once the inn is open, the house is a home and every place is at least inked, and it
asks for every place to be painted. Its thanks is the bell ringing, followed by a
short ending that says what happened and on which day, and then the game goes on:
nothing is closed. From the day the bell hangs it strikes the hours of the day for
whoever is in the orchard.

| Quest | Asks | Gives |
| --- | --- | --- |
| The count of the hours | meet Wren (after the orchard is inked) | friendship |
| A rope for the bell | 4 lengths of twine | friendship |
| A tongue of bronze | 4 copper nuggets, a quartz crystal | friendship |
| Hung true | 4 planks, 2 stones | the bell hangs in its frame |
| The last stroke | every place painted | the ending |

Side quests that the last one does not wait for can still be finished afterwards.

**The sketchbook.** Everything the traveller has ever held is entered in a
sketchbook, opened from the bag: a page per kind of item (gathered, seeds, grown,
fish, mined, made, dishes, furniture), with the name of what was found and a blank
for what was not, and a count of the villagers met and the places painted. A first
find is told with its gain ("+1 apple, new in your sketchbook"), and the find that
completes a page is announced. The story fills about three quarters of it; the
rest, the plants and fish of each season above all, is for those who go looking. It
is the long game: nothing in it is ever lost, and nothing hurries it.

**Errands.** Once the Meadow has its colours back, villagers the traveller has met
have errands: an everyday one, and one for the season. They are made, not written:
each morning the game works out what the traveller could get hold of now (what
grows, swims and is mined in the places they can walk to with the tools they have,
and whatever their recipes make of that) and someone asks for a little of
something from that list that they like. The season's errand asks for the season's
plant and, of a traveller with a rod, its fish.

- Nothing that needs seeds is ever asked for, and an everyday errand never asks for
  something that keeps to a season, so no errand can be out of reach. A property
  test checks it over random states of the game, and the test player runs a week
  of errands after the story.
- An errand never runs out. The next everyday errand comes the day after the last
  one was done; the season's is replaced when the season turns, done or not.
  Ignoring them costs nothing.
- They are thanked with friendship and with seeds, which is what keeps the garden
  going once the quests' seeds are used up.
- The story comes first: the goal only points at an errand when no quest has
  anything to do. The journal always lists them.

**How long it is.** The test player, who only ever follows the goal, finishes all 48
quests and paints the five places in 124,737 ticks: about 69 minutes of play, a
little under seven days of the valley. A person will take longer.

## What the game never does

- No purchases of any kind.
- No energy bar that stops play.
- No pressure to return: nothing is lost by being away, no timers expire, no streaks.

## Experience

- **iPhone Safari first**: touch, portrait, one hand. Then desktop and landscape.
- **One clear contextual action**, always visible.
- **The current goal is always on screen**, with where to go.
- **The goal never leads to something that is not there.** When every plant of a
  kind has been picked in a place, the goal leads to the nearest place the traveller
  can walk to where one can still be picked; when a quest asks for several things, it
  leads to one that can be got; when all there is to do is wait (for plants, fish or
  rocks to come back, or a crop to grow), it says so, marks nothing, and only then if
  no quest and no errand has anything else to do. The owner's test found the goal
  leading to twigs that had already been gathered.
- **A conversation is one window**: while a villager has more to say (a quest to
  thank for, the next one to give, an errand), the conversation shows one button,
  Continue, and the next line takes the place of the last. The owner's test of
  milestone 3 found that pressing "Talk to" again for each line was not understood.
- **A tutorial inside the game**, which can be skipped at any moment and turned
  back on in the settings. The owner's test of milestone 3 found the first minutes
  were not understood with a goal tag and one hint alone. A new game now opens on
  a card that says what the game is, and then teaches one thing at a time, when it
  is the thing to do: how to walk, what the yellow tag is, what the button does,
  that a conversation goes on, how to gather, to take things back, what a recipe
  needs, how to use the workbench. Each lesson is read off the game itself (how
  far the traveller has walked, who they have met, what their bag holds), never
  stored, so a game saved in the middle comes back to the right one. It ends with
  the three quests of the introduction, on a last card that says what to remember.
- **Feedback for every action**, seen and heard.
- **Saves itself**; exports and imports; versioned migrations. A new game can be
  started from the settings: the game in play is kept and can be brought back, and the
  tutorial is on again.
- **Accessibility**: text size, contrast, reduced motion, colour-blind modes, separate
  volumes.
- **French and English**, switchable at any time, written natively in each.
