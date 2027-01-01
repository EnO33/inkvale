# 4. Simulation: fixed ticks, integers only, intents in

Date: 2027-01-01. Status: accepted.

## Context

The simulation must be pure and deterministic, separate from rendering, and testable
without a browser. It will grow to hold crops, schedules, quests and saves; a save made
on one device must replay on another.

## Decision

- **Fixed step.** 30 ticks per second of game time. The island turns frame time into
  whole ticks (`packages/app/pace.blood`), at most four per frame, and the picture blends
  between the last two ticks.
- **Integers only.** Positions and heights are whole millimetres; directions are vectors
  of length 1000. There is no floating point in `packages/sim`, so a result cannot depend
  on how a platform rounds or fuses floating-point operations. Rendering and input use
  floats freely: they never feed back into the simulation except as an integer intent.
- **Seeded.** The ground and the trees come from the zone's seed: lattice noise from
  `std.rand.splitmix_word` and placement from `std.rand.seeded`. Nothing reads a clock or
  ambient randomness; the package has no capabilities, so the compiler enforces it.
- **Intents in.** Each tick takes one `Intent` (where the player wants to go). The
  camera turns screen directions into ground directions before the simulation sees them.
- **The ground is the drawn ground.** `Terrain.height_at` interpolates over the same two
  triangles per cell that the renderer draws, so a foot placed at that height touches the
  mesh.

## Consequences

- The same intents replay to the same world on every platform; a property test checks
  it, and another checks that no walk ends inside a trunk or outside the zone.
- Integer geometry needs care with rounding: leaving a trunk rounds away from it, so the
  player is never left a millimetre inside.
- 30 ticks per second is enough for walking; anything that must feel instant (a tap, a
  camera move) is handled in the island, outside the simulation.
