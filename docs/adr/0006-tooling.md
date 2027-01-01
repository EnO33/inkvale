# 6. Tooling: one Blood program, no other language

Date: 2027-01-01. Status: accepted.

## Context

The project allows no dependency besides Blood and blood-web, and all of its own code is
Blood. It still needs a build orchestrator, a site assembler, a static server, a headless
browser test at an iPhone's size, a size budget and a commit-message check.

## Decision

`packages/tools` is one native Blood program, `blood run inkvale.tools.main -- TASK`:

| Task | What it does |
| --- | --- |
| `build` | Builds the island to WebAssembly and assembles the site (`packages/site`, on `web.build.Site`). |
| `verify` | Check, lint, tests, property tests with 200 seeds, build, browser test, size budget; prints a timing table. CI runs exactly this. |
| `shots` | Builds and takes the reference pictures for `docs/shots/`. |
| `commits` | Checks commit subjects and the pull request title against Conventional Commits. |
| `serve`, `browse`, `shoot`, `budget` | The second-process halves of the above, run on a built site. |

The browser test is a Chrome DevTools Protocol client over Blood's `http` WebSocket
client, driving the runner's Chromium: 390 by 844 CSS pixels, touch input dispatched with
`Input.dispatchTouchEvent`, an iPhone user agent. It is adapted from the one written for
blood-factory.

There is no shell, Python or JavaScript tooling. The only shell is inside the CI action
that installs the toolchain, because Blood cannot install itself.

## Consequences

- Local and CI verification cannot drift: they are the same program.
- The browser test needs two processes (a server and a driver); `verify` builds the
  program once as `target/tools` and starts it twice.
- `http` brings `tls` and `schedule`, which the workspace grants capabilities to. The
  link to Chromium is a cleartext loopback WebSocket, so the program provides
  `tls.Disabled` and `http.LiteralLookup`.
- The browser test runs Chromium with software WebGL. It proves the page mounts, draws,
  tests depth, takes touch input and saves settings. It proves nothing about Safari or
  about frame rate on a phone.
- Frame cost cannot be timed inside the module (a freestanding WebAssembly module has no
  clock), so the budget is measured from outside: script time per frame from DevTools.
