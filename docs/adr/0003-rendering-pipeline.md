# 3. Rendering: flat washes in 3D, the drawing made in one screen pass

Date: 2027-01-01. Status: accepted. The milestone 0 build held a constant 60 frames per
second in Safari on the owner's iPhone.

## Context

The look is an illustration: ink outlines of varying weight, flat watercolour washes,
paper grain, hatching in the shade, and three stages per place (pencil, ink, paint).
The scene is real 3D with credible light. The adapter offers float vertex attributes,
`drawArrays` with instancing, RGBA textures, one colour attachment per framebuffer and,
with our patch, depth.

## Decision

Three passes per frame, all built in `packages/render`:

1. **Shadow pass.** The scene's depth from the sun, into a depth-only target (2048 pixels
   square on high detail, 1024 on low), over a square of ground around the camera's
   focus. The map moves in whole texels so shadows do not crawl.
2. **Wash pass.** The scene into a colour target with a depth texture. Each fragment
   writes its wash: the surface colour in a lit tone or a cooler shaded tone, with no
   gradient between. Alpha carries what the next pass needs: an outline group in six bits
   and a hatching density in two.
3. **Ink pass.** One full-screen draw onto the canvas that reads the wash, its alpha and
   the depth texture, and makes the drawing:
   - **outlines** where depth jumps (silhouettes, sharp ridges) and where two outline
     groups touch; the line is drawn on the nearer surface only, its width follows a
     slowly varying pen pressure and the distance, and its position trembles by a pixel
     or two;
   - **hatching** across shaded surfaces, sparse, dense or crossed;
   - **pigment and paper**: the wash is darkened in the hollows of a tiling paper
     texture and pooled in its blotches, then multiplied onto the paper colour;
   - **the stage**: one number walks from pencil (graphite lines and hatching on bare
     paper) through ink (black lines, a trace of colour) to paint;
   - the sky, and the on-screen stick.

Everything is one vertex format (position, normal, colour, outline group, sway) drawn
instanced, so trees are one draw per species. Wind is a vertex displacement weighted by
height. The ground, the trees and the figure are meshes generated at start-up from a few
solids (`shapes.blood`); nothing is loaded.

## Why not the alternatives

- **Inverted hulls for outlines** double the vertices, cannot ink creases or the line
  where two objects touch, and give a uniform mechanical line.
- **Two colour targets** (one for colour, one for normals) would need the adapter to
  support multiple render targets, a larger patch. Six bits of outline group plus the
  depth texture give the lines we want from a single pass of geometry.
- **Doing the style per object in the scene shader** would scatter the three stages over
  every material. One pass owns the look, so the look changes in one place.

## Consequences

- Cost is dominated by pixels, not geometry: the ink pass reads 5 texels per pixel on
  sky and 20 on geometry at high detail (12 at low). High detail caps the target at 2
  pixels per CSS pixel and low at 1.25, which is what the graphics setting changes.
  Whether this holds 60 frames per second on an iPhone was the question milestone 0
  existed to answer; on the owner's iPhone it does.
- Hatching and grain are fixed to the screen, like a sheet of paper under the scene, so
  they slide over surfaces when the camera moves. This is accepted for now and listed in
  the art direction as an open question.
- Whatever hides the character is cut away in the wash pass rather than faded, because
  there is no blending between the wash and what is behind it.
- There is no transparency. Water turned out not to need it: see ADR 7. Glass, if
  it ever comes, would need a blended pass after the wash pass.
