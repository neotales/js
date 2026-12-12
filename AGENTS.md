# neotales/js

Standalone coordination repository for JavaScript libraries. `std/` and `os/` are independent local checkouts, never submodules. Keep automation local/read-only unless explicitly authorized otherwise. No credentials, publishing, releases, tags, or remote operations without a separate task.

## Layout and workflow

- `REPOS.md` is the inventory and dependency reference; update it with package changes.
- Each optional checkout accepts `jsr/<name>` + `npm/<name>` at its root, or nested under its matching area directory.
- Child package clones and generated trees are ignored; do not stage them.
- Default branch is `dev`; no `main`/`master`.
- New scripts use VaelJS (`vjs`) and erasable TypeScript `.vts`/`.ts`. Bun and Deno remain compatibility tools for their existing package test lanes, not the default for new automation.
- `vjs ./eng/check-inventory.vts` checks local `./std` and `./os` package shapes, with no network access or publishing.
