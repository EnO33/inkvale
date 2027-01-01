# Vendored from blood-web

`blood-gpu.js` is blood-web's WebGL2 adapter (`js/blood-gpu.js`) with one patch, and
`blood-audio.js` is blood-web's audio adapter (`js/blood-audio.js`) exactly as it is
upstream. They are the only JavaScript in this repository. The reasons are in
[ADR 2](../../docs/adr/0002-depth-testing.md).

| | |
| --- | --- |
| Upstream repository | https://github.com/anomalyco/blood-web |
| Upstream commit | `8c85c3e72a82c64792a0ede1a312526b9948f596` (head of `dev` on 2027-01-01) |
| Upstream file | `js/blood-gpu.js`, SHA-256 `d7401e90016dc64d86d1c12ed8f7c563a383d836bb96512f4fe84813c4b41094` |
| Patch | `depth.patch`: 53 added lines, none changed or removed |
| Patched file | `blood-gpu.js`, SHA-256 `4997ff8b0bb5c81652d9b7db56372384a3d254804d59bb3f5bfcf1e983082edf` |
| Unpatched file | `blood-audio.js`, the same as upstream `js/blood-audio.js`, SHA-256 `d934e02693c74986deb873fd9dab7132477082526e8111995061c92cb3aa8972` |

The files are vendored because blood-web's site builder does not ship its optional
adapters. The WebGL2 adapter is also patched, because upstream has no depth testing
([blood-web issue 118](https://github.com/anomalyco/blood-web/issues/118)).

## What the patch adds

Four opcodes, numbered from `0xd0` so they cannot collide with opcodes upstream adds
after `32`:

| Opcode | Operands | Effect |
| --- | --- | --- |
| `0xd0` set depth | mode byte: 0 off, 1 test, 2 test and write | enables or disables `DEPTH_TEST` and sets the depth mask |
| `0xd1` clear depth | none | clears the depth buffer of the bound target |
| `0xd2` create depth texture | id, width, height | a `DEPTH_COMPONENT24` texture, usable as an attachment and as a sampler |
| `0xd3` create target | id, colour texture id, depth texture id | a framebuffer with a depth attachment; colour id 0 makes it depth-only |

Nothing else changes. The canvas context is still created without a depth buffer: the
game draws into its own targets and copies the result to the canvas.

The Blood side is `packages/render/gl.blood`. The adapter accepts mode 1 (test without
writing), which transparent surfaces will need; `gl.blood` does not offer it until
something uses it.

## Checks

- `blood run inkvale.tools.main -- verify` refuses to run if `blood-gpu.js` does not
  have the SHA-256 above (`packages/tools/steps.blood`).
- The browser test replays a depth probe through this file in a real WebGL2 context.
- `packages/render/gl_tests.blood` checks that the opcodes shared with upstream are
  encoded exactly as blood-web's own `web.GpuBuffer` encodes them.

## Reproducing the file

```sh
git clone https://github.com/anomalyco/blood-web && cd blood-web
git checkout 8c85c3e72a82c64792a0ede1a312526b9948f596
git apply /path/to/inkvale/vendor/blood-web/depth.patch
sha256sum js/blood-gpu.js
```

## Updating

1. Change the blood-web commit in every `package.blood` that names it, and run
   `blood pkg lock`.
2. Copy the new `js/blood-gpu.js` and apply `depth.patch`. If upstream has gained
   depth testing, drop the patch instead and move `packages/render/gl.blood` to the
   upstream opcodes.
3. Update the hashes in this file and in `packages/tools/steps.blood`.
4. Run `blood run inkvale.tools.main -- verify`.
