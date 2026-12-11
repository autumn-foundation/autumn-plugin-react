# CLAUDE.md - autumn-plugin-react

React islands for Autumn 0.11 apps, served through the `plugin_assets`
API. Read `docs/plan.md` and `docs/adr/` first.

## Layout

| Path | Content |
| --- | --- |
| `assets/react-islands.js` | The loader. The only file in `REACT_ASSETS`. |
| `src/assets.rs` | `REACT_ASSETS` bundle (`PluginAssets::from_files`). |
| `src/plugin.rs` | `ReactPlugin`: loader bundle plus app bundles. |
| `src/island.rs` | `Island`, `MountWhen`, `PropsError`, `AttrError`, `props_json`. |
| `src/update.rs` | `PropsUpdate`: ASCII-safe `HX-Trigger` header. |
| `src/tags.rs` | `react_script()`, `react_bundle()`. |
| `tests/` | Rust: serving, conformance, markup, properties, loader source. |
| `js-tests/` | Loader tests: real React 19 (development build) in Chromium. |
| `js-tests/e2e/` | The demo binary, real htmx, default CSP. |
| `frontend/` | Reference esbuild + React 19 project for the demo. |
| `examples/react_demo.rs`, `examples/islands/` | Demo app and its committed bundle. |

## Commands

CI runs each gate through `cargo xtask <task>` (`xtask/src/repo.rs`). `cargo xtask list` shows the commands. `cargo xtask ci` runs all CI tasks in order. A new CI step is a task plus one `run: cargo xtask <task>` line. Do not put logic in the YAML.

- Lint: `cargo fmt --all && cargo xtask clippy`
- Types: `cargo xtask types` (`frontend/src/autumn-react.d.ts`)
- Rust tests: `cargo xtask test`
- Loader tests: `cargo xtask browser-setup && cargo xtask loader` (`npm test` runs them without coverage)
- End-to-end: `cargo xtask e2e`
- Rebuild the demo bundle: `npm run build:islands` (commit the output). `cargo xtask bundle-check` checks it.
- Coverage: `cargo xtask coverage` (keep ≥ 85%)
- Package: `cargo xtask package`

## Rules

- README Rust snippets are doctests. Make them compile; use `no_run`, not `ignore`.
  `tests/doc_snippets.rs` checks the TOML snippets and the version pins in the docs.
- `react-islands.js` must not use `eval`, `new Function`, `innerHTML`,
  `outerHTML`, `insertAdjacentHTML` or `document.write`.
  `tests/loader_source.rs` checks this.
- The loader never throws out of a scan. One bad island must not stop
  other islands.
- DOM calls in the loader use `Element.prototype` methods, so an element
  cannot clobber them.
- Props are always a JSON object. `Island` and `PropsUpdate` share
  `props_json`.
- A change to the attribute names, the events or the queue shape is a
  breaking change. Update README, `frontend/src/autumn-react.d.ts` and
  `tests/loader_source.rs` with it.
- Browser tests that wait for time use stubs (`requestIdleCallback`,
  `setTimeout`) or page events, not long sleeps.
- A new loader branch needs a test that fails when the branch is removed.
  Check it with a quick mutation run.
- Only a connected element gets a record. Teardown always puts the
  fallback back.
- Read loader-owned DOM state through prototype getters (`isConnected`,
  `childNodes`, …), not element properties.
- Write docs and comments in ASD-STE100: short sentences, active voice.
- Never bump the crate version unless the user asks for a release.
