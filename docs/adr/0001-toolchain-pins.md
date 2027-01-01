# 1. Pin Blood 0.0.30 and one blood-web commit

Date: 2027-01-01. Status: accepted.

## Context

Blood is pre-alpha with no backward compatibility, and blood-web tracks one Blood release
at a time. An unpinned build would break whenever either moves.

## Decision

- **Blood 0.0.30**, the latest stable release on 2027-01-01 and the one blood-web's own
  `workspace.blood` pins. It is pinned in three places that must agree: `toolchain` in
  `workspace.blood`, the `setup-blood` CI action (which also pins the archive's SHA-256),
  and the README. CI fails if the action and `workspace.blood` disagree.
- **blood-web `8c85c3e72a82c64792a0ede1a312526b9948f596`** (head of `dev` on 2027-01-01),
  as `.Git { rev }` dependencies on `pkg/web` and `pkg/web/build`. `package.lock` records
  the content hashes.
- **Blood's own packages** (`math`, `noise`, `http`, `tls`) come from the 0.0.30 release as
  `.Blood` dependencies, also recorded in `package.lock`.
- **`blood-gpu.js` is vendored** from that blood-web commit with one patch (ADR 2).
  `packages/tools` checks its SHA-256 before every build.

## Consequences

Builds are reproducible. Updating is a deliberate change that touches all pins together;
`docs/CONTRIBUTING.md` lists the steps.
