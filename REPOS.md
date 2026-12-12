# Repository inventory

Inventory verified against `/home/dev/work/js-lib` at commit `52239b9d281c8b5490c903e8d5a308eae842dd98` on 2026-12-11. It describes the eight standard-library packages in `std/jsr`; it is not a promise that another checkout has matching versions.

| Package | Direct package dependencies (within std) | Notes |
| --- | --- | --- |
| `@neotales/chars` | — | Unicode character predicates/folding |
| `@neotales/slices` | `chars` | String-oriented slice operations |
| `@neotales/strings` | `chars`, `slices` | String utilities and inflection |
| `@neotales/args` | `chars`, `slices`, `strings` | Argument parsing |
| `@neotales/env` | `args`, `chars`, `strings` | Environment expansion/export helpers |
| `@neotales/dotenv` | `chars`, `env`, `strings` | Parse/stringify and expansion |
| `@neotales/path` | — | Path operations, standalone implementation |
| `@neotales/process` | — | Host process abstraction |

The dependency map reflects package-to-package imports found in the package source; `@neotales/test` and `@neotales/assert` are test harness imports and are omitted. Self-imports are also omitted. A maintained check that parses dependency edges is future work; the current inventory script gates package identities and twin presence/name only.

## Local checkout shape

Package code is owned by its independent checkout, not this repository. The inventory checker accepts either `jsr/<package>/deno.json` and `npm/<package>/package.json` at the checkout root, or under a `std/` directory. It expects these package names:

`args`, `chars`, `dotenv`, `env`, `path`, `process`, `slices`, `strings`.

For each package, generated npm twin versions may differ from JSR source versions. Version drift is displayed, not failed; use the owning repository's build/test gates to establish generated twin validity.
