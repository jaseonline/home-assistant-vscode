# Change Log

All notable changes to the "home-assistant-vscode" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [Unreleased]

### Changed

- `@claude` (repo-template v1.8.0, `acceptEdits`) may run the npm scripts this extension builds with: `compile`, `build:theme`, `bundle`, `bundle:production`, `format`, `lint`, `test` and `test:unit`, plus `npm ci`.
- Language service lock file: `vscode-json-languageservice` 5.7.2 (matching the shipped extension) and `axios` 1.21.1.
- Dependabot ignores major updates that need code changes, and the packages whose newer releases fail the type check.
- Runtime packages: `yaml-language-server` 1.25.0 (see its changelog for changes to schema handling), `yaml` 2.9.1, `home-assistant-js-websocket` 9.9.0, `axios` 1.21.1, `@vscode/extension-telemetry` 1.5.2, `bufferutil` 4.2.0 and `utf-8-validate` 6.1.0.
- Development tooling: ESLint 10, `@stylistic/eslint-plugin` 6, mocha 12, `@vscode/test-electron` 3, Prettier 3.10.1, `typescript-json-schema` 0.68.0 and related minor updates, in both lock files. Fixed the three unused assignments that ESLint 10 reports.
- An npm override moves the `glob` and `minimatch` used by `typescript-json-schema` to patched versions (dev-only).
- Dependabot also ignores major updates of `vscode-languageclient`, which need a migration.

### Security

- npm overrides move the test tooling (mocha, `@vscode/test-cli`, `test-exclude`) to glob 14 and minimatch 11.0.10, and `serialize-javascript` to 7.1.5. Fixes five Dependabot alerts in dev-only dependencies.

## [1.1.23] - 2026-12-03

### Security

- `ws` 8.23.1, which the extension uses for its WebSocket connection to Home Assistant. Fixes GHSA-37g9-w4hg-h9qr (memory exhaustion from unbounded automatic pong responses), which affects 8.0.0 up to 8.23.0.
- `npm audit fix` in both packages: the language service has no known vulnerabilities, and nothing that ships has any. The remaining advisories are in dev-only test tooling (mocha, `@vscode/test-cli`, c8), for which no fix is available.
- Dev dependencies: glob 14 (used by the test runner), brace-expansion, form-data, terser and minimatch.

### Changed

- CI: GitHub Actions are pinned to commit SHAs. The Claude auto-review workflow skips Dependabot pull requests, which it could not review.

## [1.1.22] - 2026-11-06

### Security

- Dependencies updated with `npm audit fix` in both packages: no known vulnerabilities remain in anything that ships. This includes axios 1.21.0, which is bundled into the language server for Home Assistant REST calls, plus follow-redirects, form-data, fast-uri, ajv, yaml, lodash, brace-expansion and uuid. The remaining advisories are in dev-only test tooling (mocha, `@vscode/test-cli`, c8).

### Changed

- Releases are published by pushing a `fork-v<x.y.z>` tag: the `Release` workflow builds, tests and creates a GitHub Release with the `.vsix` and this changelog's section as notes. The build and language-service workflows skip those tags rather than running the same build again.
- `rimraf` 6.1.4; removed the redundant `.prettierignore`.

## [1.1.21] - 2026-11-05

### Changed

- README rewritten for the fork: install from a built `.vsix`, connect via **Manage Home Assistant Authentication** (SecretStorage), fork features, settings table, and the HA Neon Dark palette generated from `src/parts/palette.json`. Fixes the broken render-templates image, the upstream Marketplace link and dead wiki links.
- Added `SECURITY.md`: report vulnerabilities through GitHub private vulnerability reporting.
- CI builds and tests on Ubuntu only. The inherited Marketplace/Open VSX publish job and the failing macOS leg were removed, and Node comes from `.nvmrc`.
- Default branch renamed from `master` to `main`.

### Fixed

- The F5 debug launch hung waiting for its `npm: watch` pre-launch task: the task used tsc's `$tsc-watch` matcher, which never matches esbuild's watch output. It now uses an esbuild matcher.

### Removed

- Dead husky v4 / lint-staged configuration and the unused `lint-staged` dependency.

## [1.1.20] - 2026-10-04

### Fixed

- 11 of 23 integration schemas were generated from the wrong type: `script`, `sensor`, `binary_sensor`, `light`, `switch`, `cover`, `fan`, `lock`, `vacuum`, `weather` and `alarm_control_panel` all contained the **automation** schema (e.g. every script in `scripts.yaml` was "not allowed"). 23 mappings use a type named `File`, and the generator picked the first `File` it found among imported modules; it now resolves the type declared in the mapping's own file.
- Schema staleness: purpose-specific conditions (`condition: light.is_on` with `target`/`options`), `weekday` on time triggers, `HH:MM` times in time conditions, and null attributes in HA-saved scenes are accepted.
- `set_conversation_response` (added to the TypeScript earlier) now reaches the generated schemas.
- Generated schemas could lag a build behind (copied to `dist` before generation) or go stale on existing checkouts (`--quick` skipped whenever any JSON existed). Generation now runs first, and `--quick` regenerates when a schema source is newer than the output.

### Changed

- `home-assistant-vscode.schemaValidation` is now **on by default**, with graded severities: YAML syntax errors are errors, schema findings are warnings, and legacy syntax (`platform:` → `trigger:`, `service:` → `action:`) is information with a readable message instead of `String does not match the pattern of "LEGACY_SYNTAX^"`.

## [1.1.19] - 2026-10-04

### Fixed

- Schemas were never applied to configs on a mapped network drive (e.g. `H:\` over SSHFS/SMB): files were registered under their `realpath`, which resolves to a UNC path (`\\server\share\...`) the editor never uses. Files are now registered under their discovered path, its percent-encoded drive form (`h%3A`, as VS Code sends it) and the resolved path.
- One unresolvable file (e.g. an `!include` of a deleted file) no longer aborts schema assignment for every other file.

### Added

- `home-assistant-vscode.schemaValidation` (default **off**): report schema findings (unknown or misplaced keys) as problems. Off by default because the bundled schemas lag behind current Home Assistant syntax and produce false errors — for example every script in `scripts.yaml` is reported. YAML syntax errors and entity/area/device/label/action checks are unaffected; schemas are still used for completion and hover.

### Changed

- `haLanguageService.ts` split (1,647 → ~520 lines): reference/secret validation moved to `validation/referenceValidator.ts` (checks now run in parallel), hovers and template rendering to `hover/hoverProvider.ts`, circular-`$ref` handling to `schemas/circularRefs.ts`. Removed a no-op schema "patch" method.
- Single `FileAccessor` interface (the server copy now implements the language-service one).
- The VS Code-hosted schema tests, three of which were hard-coded to pass, are replaced by real tests that build an on-disk config which `!include`s the file under test.

## [1.1.18] - 2026-10-04

### Fixed

- Areas, devices, floors, labels and the entity registry now refresh when they change in Home Assistant (via `*_registry_updated` events), and open files are re-validated. Previously they were cached for the whole session, so re-added devices showed stale "does not exist" warnings until VS Code was restarted.
- A failed or unanswered registry request no longer stalls validation for the rest of the session: requests time out, failures are not cached, and the next call retries. The same applies to the initial entity and service load.
- One Home Assistant connection at startup instead of up to four: parallel callers share a single connection attempt, and configuration notifications that arrive mid-connect no longer force reconnects.
- Blueprint files under `blueprints/` are discovered again and get blueprint schema validation (root discovery had only been working through its fallback path).

### Changed

- Startup discovery lists the config root once and walks only the folders HA config can live in, using directory-entry types instead of a stat per file: 6.2 s → 0.45 s on a network-mounted config.
- Registry fetching is consolidated into a shared `RegistryCache`; area/floor names for entity hovers are read from the registries instead of parsed back out of completion text.
- `npm run test:unit` runs the VS Code-independent suites with plain mocha in about a second.
- Removed stray logs, the unused `.eslintrc.js`, `vsc-extension-quickstart.md` and the legacy `test:old` runner.

## [1.1.17] - 2026-10-04

### Fixed

- `Unresolved tag: !secret` (and other HA tags) errors while file discovery is still running. HA's custom tags are now registered when the language server starts instead of only after discovery and schema setup complete.
- Very slow (or never-finishing) startup discovery on large or network-mounted configs (SSHFS/SMB). Root discovery no longer walks `custom_components`, `www`, `node_modules`, `tts`, `deps` or `__pycache__` — a single icon-pack integration can add 20k+ files. `!include` / `!include_dir_*` resolution is unchanged.

## [1.1.16] - 2026-10-04

### Fixed

- Plain `device`, `area`, `floor` and `label` keys under an action's `data:` / `service_data:` are no longer validated as registry references. These names are reused as action parameters (e.g. Harmony `remote.send_command` `data.device: TV`). Plain keys are now only checked under `target`, `trigger(s)` and `condition(s)`; the `*_id` forms are still validated everywhere.

## [1.1.15] - 2026-10-04

### Fixed

- `Unresolved tag: !secret` (and `!include*`, `!input`, `!env_var`) errors on Home Assistant files when Red Hat YAML is installed. Red Hat YAML also validates the `home-assistant` language but did not know HA's custom tags; the extension now contributes a `yaml.customTags` default with the same tag list its own language server uses.

## [1.1.14] - 2026-10-04

### Fixed

- Label, area, device, floor, entity and action validation no longer report false "does not exist in your Home Assistant instance" warnings on dashboard YAML (button-card and similar custom cards):
  - keys must start the line, so `show_label: true` and `tap_action:` are no longer read as `label` / `action`;
  - block scalars (`|`, `>`) and `[[[ ... ]]]` templates are skipped;
  - list items are attributed only to their real (less-indented) parent key, so `styles.label:` no longer claims sibling CSS lists.
- Plain `label`, `area`, `device` and `floor` keys are only validated under `target`, `data`, `service_data`, `trigger(s)` or `condition(s)`; the `*_id` forms are validated everywhere.
- Inline flow mappings such as `target: { label_id: x }` are validated explicitly.

### Changed

- The six reference validators now share one indent-aware scanner (`validation/referenceScanner.ts`), removing ~1,100 lines of duplicated logic.

## Earlier versions

- Initial release
