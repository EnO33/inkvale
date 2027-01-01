# 10. Errands are made from what is within reach, and never run out

Status: accepted (milestone 3).

## Context

The game needs things to do after its story, made rather than written. The brief
rules out pressure to come back and requires that no quest be impossible.

## Decision

- At the start of a day the simulation works out everything the traveller could get
  hold of now without seeds: what grows, swims and is mined in the places they can
  walk to with the tools they have, and, to a fixed point, whatever the recipes they
  know make of that. An errand asks for something from that set.
- An everyday errand never asks for something that keeps to a season. The season's
  errand asks only for the season's things and is replaced when the season turns.
- An errand has no deadline. The next everyday errand is made the day after the
  last was done, not the day after it was made.
- Errands are thanked with seeds, so that farming, which the set leaves out, stays
  possible for ever.

## Consequences

- No errand can be out of reach when made, and none can go out of reach later:
  ways do not close, tools and recipes are not lost, and what could lapse with a
  season is either not asked for or replaced. A property test checks the first over
  random states; the test player runs a week of errands.
- A player who ignores errands loses nothing and is not shown a growing list: there
  are at most two.
- Crops and what is cooked from them are never asked for, which makes errands a
  little poorer than they could be. Asking for them would need the errand to know
  the traveller has, or can get, seeds.
- The wording is one set of lines for every villager. Lines per villager would be
  content, not design, and can be added without changing any of this.
