# Repository inventory

`std` and `os` were cataloged by read-only verification against `/home/dev/work/js-lib` at commit `52239b9d281c8b5490c903e8d5a308eae842dd98` on 2026-12-11; they are separate independent package checkouts, not submodules. The crypto package names below are an inventory expectation and have not been validated against the independent checkout here.

## Standard library (`std`)

| Package | Direct package dependencies | Notes |
| --- | --- | --- |
| `@neotales/chars` | — | Unicode character predicates/folding |
| `@neotales/slices` | `chars` | String-oriented slice operations |
| `@neotales/strings` | `chars`, `slices` | String utilities and inflection |
| `@neotales/args` | `chars`, `slices`, `strings` | Argument parsing |
| `@neotales/env` | `args`, `chars`, `strings` | Environment expansion/export helpers |
| `@neotales/dotenv` | `chars`, `env`, `strings` | Parse/stringify and expansion |
| `@neotales/path` | `chars` | Path operations; character classification uses `chars` |
| `@neotales/process` | — | Host process abstraction |

## Operating-system packages (`os`)

| Package | Direct package dependencies | Notes |
| --- | --- | --- |
| `@neotales/darwin-keychain` | — | macOS Keychain integration |
| `@neotales/is-elevated` | — | Elevation probe |
| `@neotales/linux-libsecret` | — | Linux Secret Service integration |
| `@neotales/win-cred` | — | Windows Credential Manager integration |
| `@neotales/win-registry` | — | Windows Registry integration |

## Cryptography packages (`crypto`)

| Package | Direct package dependencies | Notes |
| --- | --- | --- |
| `@neotales/age` | not cataloged | |
| `@neotales/crypto` | not cataloged | |
| `@neotales/keepass` | not cataloged | |
| `@neotales/x509` | not cataloged | |

The dependency edges and release support for these packages are not asserted by this inventory. `@neotales/test` and `@neotales/assert` are test harness imports and omitted; self-imports are not package dependencies. For `os`, cross-package source imports were absent at the referenced revision. The checker validates package identities and JSR/npm twin presence, not dependency edges.

## Local checkout shape

The independent checkouts are optional and ignored here. Place clones at `./std/`, `./os/`, or `./crypto/` (`js-std`, `js-os`, and `js-crypto`, respectively). For each area, the checker accepts either `jsr/<package>/deno.json` plus `npm/<package>/package.json` directly in that clone, or the same pair under `<area>/jsr` and `<area>/npm` inside the clone (as in `js-lib`'s `std/` and `os/` subdirectories). Missing area checkouts are reported as skipped.

The expected package sets are the tables above. For each package, the JSR source and its npm twin must both have a nonempty version and those two versions must be identical. There is no requirement that different packages share a version. Use each owning repository's build/test gates to establish generated twin validity. The crypto package set is an inventory expectation only; this check does not establish release support, dependency edges, or feature status.

The two JSR test helpers `@neotales/assert` and `@neotales/test` are allowed as extras only when their manifest names match those specifiers and `publish` is exactly `false`; they do not require npm twins. Any other extra package, or either helper without both private-manifest properties, fails inventory validation.
