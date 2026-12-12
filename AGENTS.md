# neotales/js

Standalone coordination repository for JavaScript libraries. `std/` is an independent local checkout, never a submodule. Keep automation local/read-only unless explicitly authorized otherwise. No credentials, publishing, releases, tags, or remote operations without a separate task.

## Layout and workflow

- `REPOS.md` is the inventory and dependency reference; update it with package changes.
- Local package source/twins may be laid out as `std/jsr/<name>` + `std/npm/<name>` or `std/<area>/jsr/<name>` + `std/<area>/npm/<name>`.
- Child package clones and generated trees are ignored; do not stage them.
- Default branch is `dev`; no `main`/`master`.
- New scripts use VaelJS (`vjs`) and erasable TypeScript `.vts`/`.ts`. Bun and Deno remain compatibility tools for their existing package test lanes, not the default for new automation.
- `vjs ./eng/check-inventory.vts` checks local `./std` package shape, with no network access or publishing.
