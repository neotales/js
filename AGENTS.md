# neotales/js

Standalone coordination repository for JavaScript libraries. `std/`, `os/`, `crypto/`, and `fs/` are independent local checkouts, never submodules. Keep automation local/read-only unless explicitly authorized otherwise. No credentials, publishing, releases, tags, or remote operations without a separate task.

## Layout and workflow

- `REPOS.md` is the inventory and dependency reference; update it with package changes.
- `docs/multi-runtime-architecture.md` is the multi-runtime design reference (bind-once dispatch, decoupled runtime subpaths, npm conditional exports, ClearScript retirement in favor of VaelJS in .NET); update it with architecture changes.
- Each optional checkout uses the clean flat root `jsr/<name>` + `npm/<name>` layout (no nested `<area>/jsr` folders), across `js-std`, `js-os`, `js-crypto`, and `js-fs`.
- Child package clones and generated trees are ignored; do not stage them.
- Default branch is `dev`; no `main`/`master`.
- New scripts use VaelJS (`vjs` `v0.0.0-alpha.16`) and erasable TypeScript `.vts`/`.ts`, on native `vael:fs`/`vael:path` (no `node:*` imports). Bun and Deno remain compatibility tools for their existing package test lanes, not the default for new automation.
- Tasks live in `vael.jsonc`: `vjs tasks` lists them, `vjs check` runs `check:inventory` + `check:pins`. CI pins VaelJS `v0.0.0-alpha.16` (SHA256SUMS-verified) and runs `vjs check` plus a native-mode (`--no-node-compat --no-node-globals`) pass.
- `vjs ./eng/check-inventory.vts` checks local `./std` (8), `./os` (5), `./crypto` (4), and `./fs` (3) package shapes — 20 packages across 4 families (JSR/npm twin match; intra-family version drift is a warning), with no network access or publishing.
- `vjs ./eng/check-action-pins.vts` verifies every third-party `uses:` in `.github/workflows/*.yml` is pinned to a 40-char commit SHA with a `# v...` comment; test via `vjs test eng/check-action-pins.test.vts`.
