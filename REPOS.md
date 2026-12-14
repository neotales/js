# Repository inventory

All four families are validated against their independent local checkouts (not submodules) — **20 packages across 4 families**: `std` (8), `os` (5), `crypto` (4), and `fs` (3). `std` and `os` are at lockstep `0.1.0-alpha.1`, `crypto` at lockstep `0.0.0-alpha.0` (`age`, `crypto`, `keepass` → `crypto`, `x509`), and `fs` at lockstep `0.1.0-alpha.0` (`@neotales/fs`, `@neotales/fs-acl`, `@neotales/archive`). `vjs check` confirms every JSR/npm twin pair shares its family version.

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
| `@neotales/age` | — | Age encryption |
| `@neotales/crypto` | — | Cryptographic primitives |
| `@neotales/keepass` | `crypto` | KeePass (KDBX) |
| `@neotales/x509` | — | X.509 certificates |

## Filesystem packages (`fs`)

| Package | Direct package dependencies | Notes |
| --- | --- | --- |
| `@neotales/fs` | — | Cross-runtime filesystem operations aligned with `vael:fs` |
| `@neotales/fs-acl` | — | Filesystem ACL, POSIX mode, and xattr operations aligned with `vael:fs/acl` |
| `@neotales/archive` | — | Hardened archive creation, listing, reading, and extraction (tar, tar.gz, tar.zst, zip) aligned with `vael:archive` |

`@neotales/test` and `@neotales/assert` are test harness imports and omitted; self-imports are not package dependencies. For `os` and `fs`, cross-package source imports were absent. The checker validates package identities, JSR/npm twin presence, and twin version equality, not dependency edges.

## Multi-runtime architecture

Library structure across VaelJS (native & Lite), Bun, Deno, Node.js, Ende, txiki.js, QuickJS-ng, Cloudflare `workerd`, JerryScript, and browsers — universal bind-once `.`, decoupled `./vael`/`./bun`/`./deno`/`./node`/`./txiki` subpaths, and npm conditional `"exports"` — is specified in [docs/multi-runtime-architecture.md](docs/multi-runtime-architecture.md). **ClearScript (.NET V8) support is retired**: Neotales is implementing VaelJS support directly in .NET instead.

Two npm conditional-export profiles are in use: (1) the full 3-layer host-coupled profile (`env`, `process`, `js-os`) with isolated `./vael`/`./bun`/`./deno`/`./node`/`./txiki` subpaths; and (2) the **native VaelJS acceleration tier** — `["vael", "import", "default"]` on `"."` plus an explicit `./vael` subpath and bind-once `.` — for compute/parser-heavy libraries with a Rust-native `vael:*` builtin (`strings`, `dotenv`, `path`, `slices`), keeping pure-JS fallbacks and additive JS-only exports intact elsewhere. `@neotales/args` (no `vael:args` builtin yet) and `@neotales/chars` (per-codepoint JS↔Rust crossing is slower than inlined JS lookup tables on JIT `vjs`) intentionally stay pure JS without a `"vael"` condition.

Every exported declaration (including runtime subpaths) must also carry lint-clean JSDoc — `deno doc --lint` with 0 errors (`missing-jsdoc`, `private-type-ref`, `missing-return-type`), and per callable: summary, every `@param`, `@returns` (non-void), accurate `@throws`, and a fenced `@example` importing from the exact exported package/subpath in `deno.json`. This is enforced by the automated `check:jsdoc` gate (`eng/scripts/check-jsdoc.vts`, wired into each package repo's `vjs check`).

## Release strategy

Mirrors `neotales/rs` (lockstep family repo + bare annotated SemVer tag):

- **Lockstep per family:** every publishable JSR manifest (`deno.json`, plus its synced `ende.json` copy) and its generated npm twin (`package.json`) in a family repo shares the exact version of the release tag (`v` stripped). Private harnesses (`publish: false`) stay unversioned. Current targets: `v0.1.0-alpha.1` for `js-std`/`js-os`, `v0.0.0-alpha.0` for `js-crypto` (first publication), and `v0.1.0-alpha.0` for `js-fs` (first publication).
- **Bare annotated tags only:** `git tag -a vX.Y.Z[-alpha.N|-beta.N|-rc.N] -m "vX.Y.Z..."` (never lightweight, CalVer, or area-prefixed tags).
- **OIDC publishing:** each family repo has a top-level `.github/workflows/release.yml` (no reusable-workflow indirection); the `publish` job alone carries `environment: production` and `id-token: write`, is gated to tag refs, and publishes to npm/JSR via trusted publishing. `check`/`preflight` jobs get `contents: read` and no environment, so they cannot mint a token.

## Unported & planned family repos

Six packages from the archived `js-libraries` tree remain unported. The five published at `0.0.0` (`ansi`, `exec`, `fmt`, `results`, `secrets`) need breaking-change treatment (alpha/first-post-split release with migration notices) when aligned to `vael:*`; `config` was never published and can be redesigned cleanly.

| Package | Target family repo | Direction |
| --- | --- | --- |
| `@neotales/ansi` | `js-std` | Align to `vael:ansi` (pure functional signatures; drop the mutable settings singleton) |
| `@neotales/fmt` | `js-std` | Align to `vael:fmt` and its subpaths |
| `@neotales/results` | `js-std` | Redesign to `vael:results` (`Ok`/`Fail`) + `vael:error` companion |
| `@neotales/secrets` | `js-crypto` | Moves out of `std`; build on `vael:crypto` AEAD/envelope primitives |
| `@neotales/exec` | `js-exec` (new; mirrors `rs-exec`) | Align to `vael:exec`: argv-only (no implicit shell), `CommandStatus` returns from `run*` |
| `@neotales/config` | `js-config` (new; mirrors `rs-config`) | Clean redesign around an immutable snapshot; future `@neotales/config-keepass` restores the KeePass bridge dropped from `keepass` |

Alignment means probing `vael:*` first (via `Vael.getBuiltInModule`) with portable fallbacks, not a 1:1 port. The `vael:fs` convention in particular: use `cp`/`utimes`/`isDir`/`isFile` naming, and drop `exists`/`existsSync` in favour of `isNotFoundError`/`isAlreadyExistsError`/`isPermissionDeniedError` — attempt the operation and classify the error instead of existence-probing first.

Beyond the unported six, the roadmap mirrors `neotales/rs` with candidate net-new families (`js-resilience`, `js-gotmpl`, `js-ssh`, `js-db`) for portable `vael:*` modules; none are inventoried here until they exist as checkouts.

## Local checkout shape

The independent checkouts are optional and ignored here. Place clones at `./std/`, `./os/`, `./crypto/`, or `./fs/` (`js-std`, `js-os`, `js-crypto`, and `js-fs`, respectively). All four family repos now use the clean flat root layout: `jsr/<package>/deno.json` plus `npm/<package>/package.json` directly in the clone (no nested `<area>/jsr` or `<area>/npm` folders). Missing area checkouts are reported as skipped.

The expected package sets are the tables above. For each package, the JSR source and its npm twin must both have a nonempty version and those two versions must be identical. Within a lockstep family the packages should additionally share one version (reported as a warning on drift; see [Release strategy](#release-strategy)); different families may differ freely. Use each owning repository's build/test gates to establish generated twin validity. This check does not establish dependency edges or feature status.

The two JSR test helpers `@neotales/assert` and `@neotales/test` are allowed as extras only when their manifest names match those specifiers and `publish` is exactly `false`; they do not require npm twins. Any other extra package, or either helper without both private-manifest properties, fails inventory validation.
