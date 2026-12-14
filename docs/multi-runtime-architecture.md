# Multi-runtime architecture

How Neotales JavaScript libraries are structured to run across many
runtimes without per-call branching or coupled runtime adapters.

## Goal

Neotales JavaScript libraries target as many JavaScript runtimes as
practical — **VaelJS** (native and Lite), **Bun**, **Deno**, **Node.js**,
**Ende**, **txiki.js**, **QuickJS-ng**, **Cloudflare `workerd`**,
**JerryScript**, and **browsers** — without forcing every consumer to pay
per-call runtime branching or parse unrelated runtimes' FFI glue.

Design rules that follow from the goal:

- **Erasable TypeScript** (`.ts`/`.vts`): type-only syntax that runtimes can
  strip; no enums, namespaces, or constructor parameter properties.
- **Zero top-level `await`**: importing a module never blocks on host setup,
  so import stays cheap and predictable everywhere.
- **Pure-JS fallbacks** where host Web APIs are absent: e.g. UTF-8 handling,
  Base64, or URL parsing written in portable JavaScript for constrained
  hosts (QuickJS-ng, JerryScript, embedded environments) instead of assuming
  a host builtin exists.
- **Native acceleration only where it proves out:** a package gains a
  `"vael"` condition and a `./vael` subpath only when a Rust-native `vael:*`
  builtin makes its compute/parser-heavy core measurably faster (see the
  native VaelJS acceleration tier below); the pure-JS implementation remains
  the fallback for every other runtime.
- **Mandatory JSDoc:** every exported declaration carries lint-clean JSDoc,
  enforced by the automated `check:jsdoc` gate (see the JSDoc standard
  below).

### ClearScript retirement

**ClearScript (.NET V8) support is retired** across `neotales/js`,
`js-std`, `js-os`, `js-crypto`, and `js-fs`. Neotales is implementing **VaelJS
support directly in .NET**, which supersedes ClearScript as the .NET
JavaScript embedding path. ClearScript host projects, test scripts, CI
matrix lanes, and npm keywords are removed; pure-JS fallbacks (UTF-8,
Base64, `file://`, `otpauth://`, zero top-level `await`) stay, because
QuickJS-ng, JerryScript, and constrained embedded hosts still rely on them.

## Costs this architecture eliminates

1. **Per-call runtime branching.** Hot functions (for example environment
   accessors, `process.cwd()`/`chdir()`, path `cwd()`, elevation probes)
   previously walked multi-runtime `if/else` chains and repeated
   `Vael.getBuiltInModule(...)` lookups on every invocation.
2. **Coupled runtime subpaths.** A runtime subpath previously routed through
   shared multi-backend barrels that statically imported every runtime's FFI
   adapter, so importing one runtime parsed all of them.

## The three-layer dispatch & packaging architecture

### 1. Universal `.` (`mod.ts`) with bind-once dispatch

JSR (`deno.json`) only allows flat string paths in `"exports"` (no
conditional export objects), and npm consumers on browsers, edge workers,
QuickJS-ng, or other runtimes fall through to `"import"`/`"default"`.
Therefore `"."` (`mod.ts`) remains universal and uses **bind-once
dispatch**: the host runtime is resolved once per module lifetime, never on
every call.

- **Cheap host globals (`env`, `process`, `path`):** detect the host once at
  module initialization and bind exported functions directly to the active
  adapter.
- **Native / FFI modules (`js-os`):** select and cache the active backend
  lazily on first call. Importing never triggers `dlopen()` and never needs
  top-level `await`; once resolved, subsequent calls hit the cached backend
  handle directly.

Illustrative bind-once entrypoint (cheap host globals):

```ts
// mod.ts — resolve once, then export the bound functions directly.
import { getVaelEnvBackend } from "./_vael_env.ts";
import { getHostEnvBackend } from "./_host_env.ts";

type EnvBackend = { get(name: string): string | undefined };

const backend: EnvBackend = getVaelEnvBackend() ?? getHostEnvBackend();

export function get(name: string): string | undefined {
  return backend.get(name);
}
```

Illustrative lazy FFI entrypoint (no `dlopen()` at import, no top-level
`await`):

```ts
// mod.ts — backend selected and cached on first call only.
import type { Backend } from "./_core.ts";

let cached: Backend | undefined;

function backend(): Backend {
  cached ??= loadNativeBackend(); // first call only; cached afterwards
  return cached;
}

export function readSecret(service: string, account: string): string | null {
  return backend().readSecret(service, account);
}
```

Result: zero per-call branching for JSR root imports, `npm.jsr.io`, and npm
`"import"`/`"default"` fallbacks.

### 2. True decoupled runtime subpaths (`./vael`, `./bun`, `./deno`, `./node`, `./txiki`)

Every host-coupled package splits its module graph into pure core logic plus
one single-runtime adapter per subpath:

```text
<package>/
├── _core.ts / types.ts / errors.ts
│     Pure shared logic (validation, encoding, errors, types, a factory
│     taking a Backend interface). ZERO runtime globals or FFI imports.
├── vael.ts    (export "./vael")
│     Imports ONLY pure core + Vael.getBuiltInModule("vael:...") bound once.
├── bun.ts     (export "./bun")
│     Imports ONLY pure core + Bun adapter / ffi_bun.ts.
├── deno.ts    (export "./deno")
│     Imports ONLY pure core + Deno adapter / ffi_deno.ts.
├── node.ts    (export "./node")
│     Imports ONLY pure core + Node adapter / ffi_node.ts
│     (+ ffi_koffi.ts where applicable).
├── txiki.ts   (export "./txiki")
│     Imports ONLY pure core + txiki adapter / ffi_txiki.ts.
└── mod.ts     (export ".")
      Universal bind-once selector — the ONLY file allowed to wire
      multiple adapters.
```

Importing a runtime subpath therefore never statically imports or parses
sibling runtime adapters or multi-backend `ffi.ts` barrels. This is enforced
by a **static import-graph isolation check in CI**: walk static `import` /
`export ... from` edges from each `./<runtime>` entrypoint and fail the build
if any single-runtime entrypoint transitively imports a sibling runtime's
adapter or the multi-backend universal barrel (`ffi.ts`, `mod.ts`, etc.).

### 3. Automatic npm conditional `"exports"`

The npm twin is generated from `deno.json` at build time (via `dnt` in
`eng/scripts/transpile.ts`). For packages that ship isolated runtime
subpaths, the generated `package.json` emits WinterCG / WinterTC Runtime
Keys on `"."`, nesting `"types"` first in every condition:

```json
{
  "exports": {
    ".": {
      "vael":   { "types": "./types/vael.d.ts", "default": "./esm/vael.js" },
      "bun":    { "types": "./types/bun.d.ts",  "default": "./esm/bun.js" },
      "deno":   { "types": "./types/deno.d.ts", "default": "./esm/deno.js" },
      "node":   { "types": "./types/node.d.ts", "default": "./esm/node.js" },
      "import": { "types": "./types/mod.d.ts",  "default": "./esm/mod.js" },
      "default": { "types": "./types/mod.d.ts", "default": "./esm/mod.js" }
    },
    "./vael":  { "types": "./types/vael.d.ts",  "default": "./esm/vael.js" },
    "./bun":   { "types": "./types/bun.d.ts",   "default": "./esm/bun.js" },
    "./deno":  { "types": "./types/deno.d.ts",  "default": "./esm/deno.js" },
    "./node":  { "types": "./types/node.d.ts",  "default": "./esm/node.js" },
    "./txiki": { "types": "./types/txiki.d.ts", "default": "./esm/txiki.js" }
  }
}
```

Key-order and typing rules:

1. **`"vael"`, `"bun"`, and `"deno"` MUST precede `"node"`.** Bun's active
   condition set is `["bun", "node", "import", "default"]` and Deno's is
   `["deno", "node", "import", "default"]`; both include `"node"`, so putting
   `"node"` earlier would break Bun and Deno routing.
2. **`"import"` and `"default"` MUST appear last** and point to
   `./esm/mod.js` (the universal bind-once entrypoint).
3. **`"types"` MUST be first** inside every nested condition object so
   TypeScript (`node16`, `nodenext`, `bundler`) resolves declarations
   cleanly.
4. **Identical public API across all conditions:** `vael`, `bun`, `deno`,
   `node`, `txiki`, and `mod` export the exact same public symbols and
   TypeScript signatures.
5. **VaelJS condition (live):** `vjs`/`vjs-lite` match `"vael"` first, so
   they route directly to `./esm/vael.js` on packages that ship the condition
   (the full 3-layer profile above and the native VaelJS acceleration tier
   below), with zero consumer changes. Packages without a `"vael"` condition
   fall through to `"import"`/`"default"` → bind-once `mod.js` (pure JS).

`deno.json` stays flat string exports (e.g. `"./vael": "./vael.ts"`) because
JSR requires flat paths there; conditional `"exports"` exist only in the
generated npm `package.json`, never hand-edited.

#### Native VaelJS acceleration tier

Some otherwise pure-JS libraries are compute/parser-heavy enough that a
Rust-native `vael:*` builtin is worth a dedicated condition — without
becoming host-coupled packages. These packages ship a second profile, the
**native VaelJS acceleration tier**, live today for `@neotales/strings`,
`@neotales/dotenv`, `@neotales/path`, and `@neotales/slices`:

```json
{
  "exports": {
    ".": {
      "vael":    { "types": "./types/vael.d.ts", "default": "./esm/vael.js" },
      "import":  { "types": "./types/mod.d.ts",  "default": "./esm/mod.js" },
      "default": { "types": "./types/mod.d.ts",  "default": "./esm/mod.js" }
    },
    "./vael": { "types": "./types/vael.d.ts", "default": "./esm/vael.js" }
  }
}
```

- **Condition profile:** `"."` is exactly `["vael", "import", "default"]`
  (types first in every condition) — there are no `"bun"`/`"deno"`/`"node"`
  conditions, because those runtimes run the pure-JS fallback via
  `"import"`/`"default"`. An explicit `./vael` subpath is also published on
  both registries (flat `"./vael": "./vael.ts"` on JSR) for consumers that
  import the native entrypoint directly.
- **Bind-once `.`:** the `deno.json` `"."` (`mod.ts`) stays the universal
  entrypoint. On npm, `"vael"` resolves `"."` straight to `vael.js`, so the
  bind-once selector has no per-call branching to do there; on JSR and in
  other runtimes `mod.ts` applies the same bind-once discipline — binding
  the native builtin once when a `vael:*` builtin is present and falling
  back to the pure-JS implementation otherwise.
- **Payoff:** multi-× to >100× speedups on `vjs` and `vjs-lite`, where the
  Rust builtin absorbs the hot compute/parser work.
- **Fallbacks and API parity:** every other runtime keeps the pure-JS
  fallback unchanged, additive JS-only exports stay intact for those
  runtimes, and the public API (symbols and TypeScript signatures) is
  identical across the `"vael"` and `"import"`/`"default"` entries — the
  native entrypoint accelerates the same exports, it does not fork them.
- **Eligibility is empirical, not automatic.** Two pure-JS packages
  deliberately stay out of the tier, with no `"vael"` condition and no
  `./vael` subpath:
  - **`@neotales/args`** — there is no `vael:args` builtin yet, so there is
    no native core to accelerate with. It stays pure JS (and joins the tier
    only if/when such a builtin lands and proves faster).
  - **`@neotales/chars`** — its predicates are per-codepoint lookups, and a
    JS↔Rust crossing on every codepoint is slower than the inlined JS lookup
    tables already used on JIT `vjs`. The crossing cost, not a missing
    builtin, is the disqualifier; it stays pure JS unless a bulk/batched
    native API changes that economics.

### Registry resolution matrix

| Registry | Import `@neotales/pkg` | Import `@neotales/pkg/<runtime>` |
| --- | --- | --- |
| **npm** | Direct runtime file on VaelJS for packages shipping a `"vael"` condition (full profile and acceleration tier), Bun, Deno, Node; universal bind-once `mod.js` on browsers, `workerd`, QuickJS-ng, txiki, unmatched runtimes, and pure-JS packages without a `"vael"` condition via `"import"`/`"default"` | Everyone importing that explicit subpath gets that single-runtime adapter (including the acceleration tier's `./vael`) |
| **JSR** (`jsr:` / `npm.jsr.io`) | Everyone (`mod.ts`, flat exports only, zero per-call branching; acceleration-tier packages bind the native builtin once when present, else pure JS) | Everyone importing that explicit subpath |

## JSR & security invariants

1. **Zero static `vael:*` / `bun:*` / `tjs:*` imports** anywhere in published
   JSR sources — including `./vael.ts`, `./bun.ts`, and `./txiki.ts`.
   `deno publish --dry-run` rejects non-standard static schemes
   (`invalid-external-import`). Always resolve builtins once via
   `Vael.getBuiltInModule("vael:...")` and bind the result.
2. **Vael capability-denial boundary (H-9):** when
   `Vael.getBuiltInModule` exists and returns `undefined` for a `vael:*` or
   `node:*` specifier (native/Lite mode or denied permission), treat that
   denial as final — **never fall back to `process.getBuiltinModule`**.
3. **JSR fast-types ("no slow types"):** every exported `const` and function
   across all runtime subpaths carries explicit type annotations.
4. **JSR doc score:** every exported runtime subpath carries a `@module`
   JSDoc header, and JSDoc is preserved on all exports (see the mandatory
   JSDoc standard below).
5. **Zero top-level `await`** and zero constructor parameter properties
   (erasable TypeScript, zero-stall imports on every runtime).

## Mandatory JSDoc standard (`check:jsdoc`)

Every exported declaration — functions, classes, constructors, public
methods, properties, interfaces, type aliases, enums, and exported consts,
**including every runtime subpath entrypoint** (`./vael`, `./bun`, `./deno`,
`./node`, `./txiki`, and domain subpaths) — MUST carry JSDoc documenting
its public contract:

- **Lint-clean:** `deno doc --lint` reports **0 errors** for the package —
  no `missing-jsdoc`, no `private-type-ref`, and no `missing-return-type`.
- **Automated gate:** each publishable package repo wires an
  `eng/scripts/check-jsdoc.vts` script into its `check:jsdoc` task and into
  `vjs check`; a lint failure fails `vjs check` (and therefore CI). The bare
  presence of a doc comment is not enough — the gate is what makes the
  standard mandatory rather than aspirational.
- **Callable completeness:** every exported callable documents a summary,
  **every** `@param`, an `@returns` for non-`void` returns, an accurate
  `@throws` matching the error types/codes the implementation actually
  throws, and at least one fenced `@example` code block.

`@example` imports must come from the **exact** exported package/subpath the
symbol lives on in `deno.json` — root symbols from the package root (e.g.
`@neotales/strings`), subpath symbols from that subpath (e.g.
`@neotales/path/vael`) — never from a sibling entrypoint, a relative path,
or a specifier that does not resolve as published.

## Package applicability & future blueprint

| Package(s) | Pattern | Details |
| --- | --- | --- |
| **Pure-JS, no `"vael"` condition** (`args`, `chars`, `js-crypto`) | Single `.` entrypoint (plus lightweight domain subpaths like `@neotales/x509/pem`) | No host-runtime branching; do not add redundant runtime subpaths. `@neotales/args` has no `vael:args` builtin yet and `@neotales/chars`' per-codepoint JS↔Rust crossing loses to inlined JS lookup tables on JIT `vjs`, so both stay pure JS. |
| `@neotales/strings`, `@neotales/dotenv`, `@neotales/slices` | Native VaelJS acceleration tier | npm `"."` = `["vael", "import", "default"]` plus explicit `./vael` subpath and universal bind-once `.`; Rust-native `vael:*` builtin absorbs the compute/parser hot path on `vjs`/`vjs-lite`, pure-JS fallback and additive JS-only exports unchanged elsewhere. |
| `@neotales/path` | Bind-once in `_globals.ts` + native VaelJS acceleration tier | Keeps its existing `./posix` and `./windows` subpaths; only `cwd()` and `isWindows` touch the host. Ships the acceleration-tier profile (`["vael", "import", "default"]` + `./vael`) like `strings`/`dotenv`/`slices`. |
| `@neotales/env`, `@neotales/process` | Full 3-layer pattern | Bind-once `.` + isolated `./vael`, `./bun`, `./deno`, `./node`, `./txiki` + npm conditional `"exports"`. |
| `js-os` (all 5: `darwin-keychain`, `linux-libsecret`, `win-cred`, `win-registry`, `is-elevated`) | Full 3-layer pattern | Decoupled from multi-backend `ffi.ts`/`registry.ts` barrels; lazy bind-once FFI on `.`; npm conditional `"exports"`. |
| `js-fs` (`@neotales/fs`, `@neotales/fs-acl`, `@neotales/archive`) | Full 3-layer pattern from day 1 | Ships isolated runtime subpaths plus universal bind-once `.` and npm conditional `"exports"`; see the `@neotales/fs` contract below. Lockstep `0.1.0-alpha.0`. |
| **Future `@neotales/exec` (`js-exec`)** | Full 3-layer pattern from day 1 | `exec` aligns to `vael:exec` (argv-only, no implicit shell). |

### `@neotales/fs` contract (`js-fs`)

`@neotales/fs` aligns to the `vael:fs` surface across isolated `./vael`,
`./deno`, `./bun`, `./node`, `./txiki` subpaths plus the universal bind-once
`.` and npm conditional `"exports"`. The `js-fs` family ships three public
packages (`@neotales/fs`, `@neotales/fs-acl`, `@neotales/archive`) at lockstep
`0.1.0-alpha.0`:

- Use **`cp` / `utimes` / `isDir` / `isFile`** naming.
- **Drop `exists` / `existsSync`** — attempt the operation and classify the
  error instead of existence-probing first.
- Provide **`isNotFoundError` / `isAlreadyExistsError` /
  `isPermissionDeniedError`** error classifiers.
