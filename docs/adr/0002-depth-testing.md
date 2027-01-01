# 2. Depth testing: a patched WebGL2 adapter, vendored and pinned

Date: 2027-01-01. Status: accepted.

## Context

A 3D scene needs a depth buffer: without one, whatever is drawn last ends up on top.
blood-web's WebGL2 adapter (`js/blood-gpu.js`) has none. Checked on 2027-01-01 at
blood-web `8c85c3e`:

- the context is created with `depth: false`;
- the `BWGL` command format has no opcode for depth testing, for clearing depth, or for
  a framebuffer with a depth attachment;
- [issue 118](https://github.com/anomalyco/blood-web/issues/118) ("WebGL2: no depth
  testing, so 3D scenes draw in the wrong order") is open, labelled `needs-design`, with
  no linked pull request;
- pull request 46, which added depth and more, was closed unmerged. The issue says
  outside pull requests are not accepted.

So it is not fixed, and no fix is scheduled.

## Options

| Option | For | Against |
| --- | --- | --- |
| **A. Patch the adapter and vendor it** | Works today. Small: four opcodes, 53 added lines, nothing upstream changed. The Blood side is ours anyway. | One JavaScript file to carry and re-apply on every blood-web update. Diverges from upstream's eventual design. |
| **B. Contribute upstream** | No patch to carry. | Outside pull requests are not accepted and the design is undecided; the timing is not ours. Needs the repository owner's agreement before anything is opened. |
| **C. Sort triangles back to front** | No JavaScript. | Wrong for intersecting and moving geometry, which is all of it: trees, a walking character, rolling ground. Sorting tens of thousands of triangles every frame on a phone. |
| **D. Create the context from a page script before the adapter does** | Keeps the adapter untouched. | Still needs JavaScript, still cannot enable the depth test or give a framebuffer a depth attachment, and relies on the browser handing out the same context twice. |
| **E. Emulate depth in shaders** (depth written to a colour target and compared by hand) | No JavaScript. | Needs two passes per object and cannot reject hidden fragments of the same draw call; fragile and slow. |

## Decision

**Option A.** `vendor/blood-web/blood-gpu.js` is the upstream file with
`vendor/blood-web/depth.patch` applied. The patch adds four opcodes and changes nothing
else:

- `0xd0` set depth mode (off, test, test and write);
- `0xd1` clear depth;
- `0xd2` create a 24-bit depth texture;
- `0xd3` create a framebuffer with a depth attachment (optionally depth-only).

The modes and the separate clear follow the design proposed in issue 118, so moving to
upstream's opcodes later is a renumbering. The opcodes start at `0xd0` so that new
upstream opcodes cannot collide with them.

The canvas context keeps `depth: false`. The game never draws 3D geometry straight to
the canvas: it draws into its own targets (ADR 3), which is where depth is needed, so
the patch does not have to touch context creation.

`web.GpuBuffer` keeps its byte buffers private, so the new opcodes cannot be appended to
it. `packages/render/gl.blood` is therefore our own encoder of the same `BWGL` format,
limited to what the renderer uses, and `Cmds.gpu` takes its bytes as it takes
`web.GpuBuffer`'s.

This patch is the single exception to "all application code is Blood".

## Safeguards

- `packages/tools` refuses to build unless the vendored file has the pinned SHA-256.
- `packages/render/gl_tests.blood` encodes the same commands with `Frame` and with
  `web.GpuBuffer` and requires identical bytes, so our encoder cannot drift from the
  pinned blood-web.
- The browser test replays the reproduction of issue 118 through the vendored adapter in
  a real WebGL2 context: a near triangle drawn first must stay in front with depth
  testing on, and must be covered with it off.
- `vendor/blood-web/README.md` says how to reproduce and update the file.

## Consequences

- The repository carries one JavaScript file of 534 lines, 53 of them ours. It is served
  unminified (about 5 KB after gzip), because minifying would need a tool outside Blood.
- Every blood-web update re-applies the patch, or drops it once upstream has depth.
- Upstream does not know about this yet. Opening an issue comment or a pull request
  there is the repository owner's call and has not been done.
