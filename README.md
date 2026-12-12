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

The check is local and read-only. It verifies the expected eight std and five os package names, matching JSR/npm twin names, and identical nonempty versions within each pair. Different packages may have different versions. It does not contact registries, build, or publish.

## Independent package checkouts

From this repository root, clone either or both package repositories into the ignored directories:

```sh
git clone https://github.com/neotales/js-std.git std
git clone https://github.com/neotales/js-os.git os
```

These are ordinary independent clones, not submodules. The commands above are documentation only; cloning is a local setup choice and performs no publish or release operation.

## VaelJS

The official Linux installation guide is [vaeljs.com/getting-started/installation](https://vaeljs.com/getting-started/installation/). To install the documented pinned release `v0.0.0-alpha.15` on Linux x86_64, download its release archive and checksum list, verify before extraction, and put `vjs` on `PATH`:

```sh
set -eu
version=v0.0.0-alpha.15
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
