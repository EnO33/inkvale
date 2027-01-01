# 9. The calendar is a function of the clock

Status: accepted (milestone 3).

## Context

Milestone 3 adds the hour of the day, four seasons and weather. Each could be state
that the simulation advances and the save stores, or a function of the one clock
the world already has.

## Decision

The hour, the day, the season and the weather are computed from the tick. The
weather of a day is drawn from the day's number with a fixed seed, so it is the same
days in every game.

## Consequences

- Nothing new is saved, and no older save needs a default for any of it.
- A test reaches any hour, season or weather by setting the tick.
- Two players on the same day of their games have the same weather. That is fine
  for a game played alone and makes a report ("it rained on day 7") reproducible.
- Weather cannot depend on what the player does, and cannot differ between places.
  If that is wanted later, it becomes state and this record is superseded.
- Changing the length of a season or the seed changes the calendar of every game in
  progress. Nothing is lost by it, since nothing is stored, but a season's errand
  can change under a player. Both are constants named in `content/calendar.blood`.
