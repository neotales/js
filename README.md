# neotales/js

Standalone local coordination repository for Neotales JavaScript libraries. The package checkout is independent and intentionally not a git submodule; this repository owns only shared inventory, guidance, and local validation automation.

## Start here

1. Read [AGENTS.md](AGENTS.md) and [REPOS.md](REPOS.md).
2. Place independent package checkouts under `std/` and/or `os/` (ignored by this repository).
3. Run the inventory check with VaelJS:

   ```sh
   # Run from this repository root; either optional checkout may be absent.
   vjs ./eng/check-inventory.vts
   ```

The check is local and read-only. It verifies the expected eight std and five os package names and that each JSR source has an npm twin with the same package name. Versions are reported but deliberately need not match: twins may lag. It does not contact registries, build, or publish.

## VaelJS

Install VaelJS using the official, current instructions at [vaeljs.com/getting-started/installation](https://vaeljs.com/getting-started/installation/), then verify with `vjs --version` (and optionally `vjs-lite --version`). The official quickstart documents direct execution of erasable `.vts`/`.ts` files. Do not assume a particular release; consult the official docs for current installation commands. Legacy Bun/Deno package workflows remain compatibility tools.

## Security

See [SECURITY.md](SECURITY.md) for private vulnerability disclosure. GitHub CodeQL and secret scanning are repository settings to enable separately; no credential scanning can be enforced by these local files alone.
