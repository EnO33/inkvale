# Game design

Inkvale is a cosy life game in the genre of long-running valley and village games. Its
world, characters, names, visuals and texts are original.

This document is the plan. What exists today is in [the roadmap](ROADMAP.md): milestone 0
has the meadow, the traveller and the look, and none of the systems below.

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
| 2 | Sidonie Vask | Dyer who makes pigment | Headscarf, stained hands, drying racks |
| 2 | Tomas Reed | Fisher who will not go back on the water | Long rod, wading boots |
| 2 | Ilse Harrow | Toolmaker | Leather apron, hammer at the hip |
| 3 | Pell | A child who flies kites to find the wind | Small, kite twice their size |
| 3 | Corvina Ash | Cook who keeps the inn | Round, ladle, layered shawls |
| 3 | Old Wren | Bell keeper who remembers the first drawing | Stooped, lantern on a staff |

Friendship grows by talking, by gifts a villager likes and by their requests. It never
drops.

## Quests

- **The main story**: why the valley faded and who drew it, told zone by zone.
- **Villager stories**: each villager's chapters, unlocked by friendship.
- **Daily and weekly requests**: generated from what the player can do now and from
  what the valley needs, drawn without close repeats.

A content test will prove that every quest can be finished with what the game gives.

## The valley

| Zone | Milestone | What it offers |
| --- | --- | --- |
| The Meadow | 0, 1 | Foraging, first plots, the first restoration |
| Hollow, the village | 1, 2 | Villagers, the player's house, the workshop |
| Mill Brook | 2 | Fishing, the mill |
| Quarry Ridge | 2 | Mining |
| The Old Orchard | 2 | Farming at scale |

The player's house grows and is furnished; the village changes as places are restored.

## The long game

Collections, an illustrated sketchbook that fills with everything found and everyone
met, seasons with their own plants and fish, and goals without an end after the story.

## What the game never does

- No purchases of any kind.
- No energy bar that stops play.
- No pressure to return: nothing is lost by being away, no timers expire, no streaks.

## Experience

- **iPhone Safari first**: touch, portrait, one hand. Then desktop and landscape.
- **One clear contextual action**, always visible.
- **The current goal is always on screen**, with where to go.
- **A short tutorial inside the game**, skippable.
- **Feedback for every action**, seen and heard.
- **Saves itself**; exports and imports; versioned migrations.
- **Accessibility**: text size, contrast, reduced motion, colour-blind modes, separate
  volumes.
- **French and English**, switchable at any time, written natively in each.
