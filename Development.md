# Development

## Tools

- Rust, pinned in `rust-toolchain.toml` (rustup installs it on first use).
- Node.js 22 or later and pnpm (`corepack enable`; the version is pinned in
  `package.json`).
- Flutter 3.32 or later for `packages/viewer-flutter`.

## Commands

| Area | Commands |
| --- | --- |
| Rust core | `cargo test`, `cargo clippy --all-targets -- -D warnings`, `cargo fmt --all` |
| WebAssembly | `cargo build -p notare-wasm --target wasm32-unknown-unknown --release` |
| Desktop editor | `cargo run -p notare-desktop -- fixtures/morning-song.notare.json` |
| Web packages | `pnpm install`, `pnpm build`, `pnpm test` |
| Flutter package | `flutter pub get` at the root, then `flutter analyze` and `flutter test` in `packages/viewer-flutter` |
| Schema | `pnpm validate:fixtures` |

`cargo build` and `cargo test` at the root skip the desktop editor, which pulls
in the GPU stack; build it with `-p notare-desktop`.

## Display list snapshots

`fixtures/display-lists/` holds the display list the core lays out for each
fixture. The web and Flutter tests read these files, so all renderers test the
same input. After an intended layout change run
`UPDATE_SNAPSHOTS=1 cargo test -p notare-layout` and commit the changes; CI fails
if they are out of date.

## CI

One workflow, `.github/workflows/ci.yml`. A `changes` job uses path filters to
decide which jobs run:

| Job | Runs when these change |
| --- | --- |
| `rust` | `crates/`, `apps/desktop/`, Cargo files, `fixtures/`, `schema/` |
| `desktop` (Linux, macOS, Windows) | `crates/`, `apps/desktop/`, Cargo files |
| `web` | `packages/viewer-core/`, `packages/viewer-angular/`, pnpm files, `fixtures/`, `schema/` |
| `flutter` | `packages/viewer-flutter/`, `pubspec.yaml`, `fixtures/`, `schema/` |
| `schema` | `schema/`, `fixtures/` |
| `dco` | every pull request |

`ci-ok` passes when every job that ran passed; make it the required check in
branch protection.
