# @geonovum/ogc-checker

## 1.4.2

### Patch Changes

- 9070ce1: Update `@geonovum/standards-checker` to 1.5.2, a dependency maintenance release. The CLI and the web app behave exactly as before;
  the checked requirements and their results don't change.

## 1.4.1

### Patch Changes

- 784542f: Update `@geonovum/standards-checker` to 1.5.1. The CLI's top-level `--help` now describes the `validate` command and shows
  example invocations, and an unknown option ends with a hint to run `--help`. The OpenLint libraries move to the releases
  1.5.1 depends on; the checked requirements and their results don't change.

## 1.4.0

### Minor Changes

- ad19ed8: Validate with [OpenLint](https://github.com/openlint/openlint) (the `openlint@1.1.2` release) instead of Stoplight
  Spectral, through `@geonovum/standards-checker` 1.5. OpenLint is the community fork of Spectral and reads the same
  rulesets, so the checked requirements don't change. The rulesets and tests now import from
  `@geonovum/standards-checker/openlint/*` instead of the deprecated `spectral/*` subpaths.

  ogc-checker now requires Node `^22.18 || >=24.0`, which drops Node 23, matching OpenLint.

## 1.3.2

### Patch Changes

- 14e4f7b: Add a `Dockerfile` with two targets: `cli` (the default) runs the `ogc-checker` CLI on a distroless,
  non-root Node image, and `web` serves the web UI with Caddy as a non-root user. See the README's
  "Docker" section for build and run commands.
- c8d91bb: Update `@geonovum/standards-checker` to 1.4.1. It builds the CLI bundle with tsdown 0.23 and keeps its
  `spectral/rulesets` entry, which the CLI loads at runtime, importable in Node. The CLI and the web app
  behave exactly as before.

## 1.3.1

### Patch Changes

- 12659b1: Update `@geonovum/standards-checker` to 1.4.0, which requires Vitest 5. The change is test tooling
  only. It moves the `toContainViolation` type augmentation onto Vitest 5's `Matchers` interface and
  drops Vitest from the package's own `dependencies`, so the peer range alone decides which Vitest a
  consumer runs. The CLI and the web app behave exactly as before.

## 1.3.0

### Minor Changes

- f9a27fb: Drop Node 20 support: `engines.node` is now `>=22.18`, matching `@geonovum/standards-checker`.
  Node 20 reached end-of-life in April 2026. Use Node 22 or 24 to run the CLI.
- Update `@geonovum/standards-checker` to 1.3.0. The CLI now resolves relative external `$ref`s
  (e.g. `"$ref": "./schema.json"`) against the input document's own location instead of the
  working directory, for both file and URL inputs. JSON output gains a `ruleset` field carrying
  the conformance class per diagnostic; `source` now always refers to the file or URL the
  diagnostic lives in.

## 1.2.0

### Minor Changes

- f10cefc: Support the approved OGC API - Processes - Part 1: Core 1.0 (18-062r2).

  `ogc-api-processes` now ships two versions: the approved `1.0.0` and the existing `2.0.0` draft. Because
  `1.0.0` is the latest final version, it is the new default for `--standard ogc-api-processes`, for the
  deprecated `--ruleset ogc-api-processes` alias, and for `/#/ogc-api-processes` in the web UI — these all
  used to select the draft. Select the draft explicitly with `--version 2.0.0` (or
  `/#/ogc-api-processes/2.0.0`).

  The 1.0 rulesets cover the Core, OGC Process Description, JSON and Job list requirements classes, validate
  against the schemas published under `schemas.opengis.net/ogcapi/processes/part1/1.0/`, and ship their own
  example document. Both versions are now assembled from one shared library of rule builders, so requirements
  that only got renamed between 1.0 and 2.0 (`/req/core/job` → `/req/core/job-op` and friends) run the exact
  same check.

  The 2.0 rulesets are otherwise unchanged, apart from two message improvements: the seven Job list parameter
  rules now append the specific mismatch detail to their violation message (`{{error}}`), matching the
  existing Core parameter rules, and `/req/ogc-process-description/json-encoding` now says what it actually
  checks (validation against `process.yaml`) instead of claiming a media-type check it never performed.

## 1.1.0

### Minor Changes

- decbb67: Adopt the **Standard → Version** model from `@geonovum/standards-checker`.

  Each OGC standard — JSON-FG and OGC API Features / Processes / Records — is now a first-class
  `Standard` that owns an explicit version, rather than a bare ruleset slug. A single `Standard[]`
  config drives both the web app and the CLI.

  - **CLI:** validate with `--standard <slug>` and optional `--version <id>` (default = the latest
    `final` version). The old `--ruleset <slug>` flag keeps working as a **deprecated** alias that
    warns on stderr and resolves to the equivalent standard/version.
  - **UI:** the header gains a standard selector and an always-visible version selector; the URL anchor
    is `/#/{standard}/{version}` and legacy single-slug URLs redirect to it.

### Patch Changes

- decbb67: Ship the examples as raw fixture files: they are imported as raw text (Vite's
  `?raw` suffix, implemented for the CLI bundle by `build-cli` since
  `@geonovum/standards-checker` 1.2.0-beta.2) and render verbatim in the editor
  with the fixtures' own formatting.
- decbb67: Update `@geonovum/standards-checker` to the final `1.2.0` release (back to a
  caret range now that the pre-release period is over).

## 1.1.0-beta.0

### Minor Changes

- decbb67: Adopt the **Standard → Version** model from `@geonovum/standards-checker`.

  Each OGC standard — JSON-FG and OGC API Features / Processes / Records — is now a first-class
  `Standard` that owns an explicit version, rather than a bare ruleset slug. A single `Standard[]`
  config drives both the web app and the CLI.

  - **CLI:** validate with `--standard <slug>` and optional `--version <id>` (default = the latest
    `final` version). The old `--ruleset <slug>` flag keeps working as a **deprecated** alias that
    warns on stderr and resolves to the equivalent standard/version.
  - **UI:** the header gains a standard selector and an always-visible version selector; the URL anchor
    is `/#/{standard}/{version}` and legacy single-slug URLs redirect to it.

### Patch Changes

- decbb67: Ship the examples as raw fixture files: they are imported as raw text (Vite's
  `?raw` suffix, implemented for the CLI bundle by `build-cli` since
  `@geonovum/standards-checker` 1.2.0-beta.2) and render verbatim in the editor
  with the fixtures' own formatting.
- decbb67: Update `@geonovum/standards-checker` to the final `1.2.0` release (back to a
  caret range now that the pre-release period is over).
