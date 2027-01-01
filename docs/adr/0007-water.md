# 7. Water: an opaque wash, not a blended pass

Date: 2027-01-01. Status: accepted. Refines ADR 3, which expected water to need a
blended pass.

## Context

Mill Brook has a pond. ADR 3 noted that the pipeline has no transparency and that water
"will need a blended pass after the wash pass". The pipeline's outline groups and
hatching live in the alpha channel of the wash target, so a blended surface would either
corrupt them or need a second target and a fourth pass, on a phone.

The look is a watercolour. Painted water is not see-through: it is a wash that is pale
at the bank and deep in the middle, with highlights left as bare paper and a line where
it meets the land.

## Decision

Water is ordinary opaque geometry in the wash pass, with no blending:

- **The surface** is a flat disc of triangles at the water's height. Each vertex takes
  its wash from how deep the water is under it (the height of the terrain there), from
  pale at the bank to blue over the deep. The ground hides it wherever the ground is
  higher, so the shoreline is the terrain's own.
- **The shore line** comes for free: water has its own outline group, and the ink pass
  draws a line where groups meet.
- **Glints** are painted by the ink pass for pixels of the water's group, from the
  pixel's place on the ground (which the pass already computes for the restoration
  wave) and the time. They drift; with reduced motion they are still.
- **What is in the water** (the shoals) is drawn just above the surface, in the water's
  own group so that it has no outline: a shadow, as one sees a fish from a bank.
- **The terrain** is hollowed by the pond, and the simulation keeps the traveller out of
  the deep part with the same circle test it uses for a tree trunk.

## Consequences

- One more draw call, no new pass, no new target, nothing for a phone to blend.
- Nothing can be seen through water: no pond bed, no reflections. If a later place needs
  them (a clear stream over pebbles), this decision is the one to revisit.
- Ponds are round. A brook that winds needs another shape of surface and another way to
  keep the traveller out of it than a circle.
