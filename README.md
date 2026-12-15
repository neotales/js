# neotales/js

Standalone local coordination repository for Neotales JavaScript libraries. The package checkout is independent and intentionally not a git submodule; this repository owns only shared inventory, guidance, and local validation automation.

## Start here

1. Read [AGENTS.md](AGENTS.md) and [REPOS.md](REPOS.md).
2. For the multi-runtime design (bind-once dispatch, decoupled runtime subpaths, npm conditional exports, and ClearScript retirement in favor of VaelJS in .NET), see [docs/multi-runtime-architecture.md](docs/multi-runtime-architecture.md).
3. Place independent package checkouts under `std/`, `os/`, `crypto/`, and/or `fs/` (ignored by this repository).
4. Run the checks with VaelJS (`v0.0.0-alpha.18` tasks in `vael.jsonc`):

   ```sh
   # Run from this repository root; optional checkouts may be absent.
   vjs tasks        # list tasks: check:inventory, check:pins, check
   vjs check        # inventory + action-pin checks
   vjs ./eng/check-inventory.vts   # inventory check directly
   vjs --no-node-compat --no-node-globals ./eng/check-inventory.vts  # native mode
   ```

The check is local and read-only. It verifies expected package names, matching JSR/npm twin names, and identical nonempty versions within each pair. Packages within one family are reported as a warning when their versions differ (lockstep families should align them); different families may differ freely. It does not contact registries, build, or publish. `vjs check:pins` verifies every third-party `uses:` in `.github/workflows/*.yml` is pinned to a 40-char commit SHA with a `# v...` comment.

## Independent package checkouts

From this repository root, clone package repositories into the ignored directories as needed:

```sh
git clone https://github.com/neotales/js-std.git std
git clone https://github.com/neotales/js-os.git os
git clone https://github.com/neotales/js-crypto.git crypto
git clone https://github.com/neotales/js-fs.git fs
```

These are ordinary independent clones, not submodules. In particular, `crypto/` is the independent `js-crypto` checkout and `fs/` is `js-fs`. All four checkouts use the flat root `jsr/<pkg>` + `npm/<pkg>` layout and validate locally at lockstep family versions (`std`/`os` `0.1.0-alpha.1`, `crypto` `0.0.0-alpha.0`, `fs` `0.1.0-alpha.0`) — 20 packages across 4 families. See the release strategy and planned family repos in [REPOS.md](REPOS.md). The commands above are documentation only; cloning is a local setup choice and performs no publish or release operation.

## VaelJS

The official Linux installation guide is [vaeljs.com/getting-started/installation](https://vaeljs.com/getting-started/installation/). To install the documented pinned release `v0.0.0-alpha.18` on Linux x86_64, download its release archive and checksum list, verify before extraction, and put `vjs` on `PATH`:

```sh
set -eu
version=v0.0.0-alpha.18
archive="vjs-${version}-linux-amd64.tar.gz"
base="https://github.com/neotales/vaeljs/releases/download/${version}"
tmp="$(mktemp -d)"
trap 'rm -rf "$tmp"' EXIT
curl --fail --location --silent --show-error "${base}/${archive}" -o "$tmp/$archive"
curl --fail --location --silent --show-error "${base}/SHA256SUMS.txt" -o "$tmp/SHA256SUMS.txt"
(cd "$tmp" && grep "  ${archive}$" SHA256SUMS.txt | sha256sum --check --strict)
mkdir "$tmp/unpacked"
tar -xzf "$tmp/$archive" -C "$tmp/unpacked"
mkdir -p "$HOME/.vael/bin"
install -m 755 "$tmp/unpacked/vjs" "$HOME/.vael/bin/vjs"
export PATH="$HOME/.vael/bin:$PATH"
vjs --version
```

Add `$HOME/.vael/bin` to your shell's `PATH` configuration if it is not already present. For other platforms or the latest official installation instructions, use the linked guide. The official quickstart documents direct execution of erasable `.vts`/`.ts` files. Legacy Bun/Deno package workflows remain compatibility tools.

## Security

See [SECURITY.md](SECURITY.md) for private vulnerability disclosure. GitHub CodeQL and secret scanning are repository settings to enable separately; no credential scanning can be enforced by these local files alone.
