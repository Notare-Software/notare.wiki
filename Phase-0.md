# Phase 0: foundations

From the roadmap: monorepo, CI, schema draft, Bravura font, fixture scores, and a
spike that draws one score in Iced, Angular and Flutter from one core.

**Gate:** the same display list paints matching images on all three platforms.

## Done in the repository skeleton

- **Monorepo.** Cargo workspace (`crates/`, `apps/desktop`), pnpm workspace for
  the `@notare` npm packages, and a Dart pub workspace for `notare_viewer`.
- **CI.** GitHub Actions with path filters: each job runs only when its part of
  the repository changed, a DCO sign-off check on pull requests, and one
  `ci-ok` job to require in branch protection.
- **Schema draft.** `schema/v1/score.schema.json` (JSON Schema 2020-12) and the
  matching Rust types in `notare-model`: load and save keep unknown fields at
  every level, newer files open read-only when `minReaderVersion` allows it, and
  the migration chain is in place (empty until v1 is frozen).
- **Fixture scores.** `fixtures/*.notare.json`: a lead sheet with a transposing
  trumpet, triplets, lyrics, a linked repeat with its own lyrics and a final
  chorus up a half step; a piano scale on two staves; and a tune with
  alternate endings and a Shelf section. Every fixture is schema-validated and
  round-tripped in CI.
- **Bravura** (OFL) with its SMuFL metadata, in `fonts/bravura/`.
- **Layout spike.** `notare-layout` turns a score into a JSON display list
  (glyphs, lines, text in staff spaces). The display list for each fixture is
  committed under `fixtures/display-lists/`, and the TypeScript and Dart
  painters are tested against those same files.

## Still to do for the gate

1. Desktop: paint the display list with Vello inside an Iced shader widget
   (today the app opens a score and reports what the core made of it).
2. Web: build `notare-wasm` with wasm-pack and let `<notare-viewer>` take a
   score instead of a ready display list; bundle Bravura.woff2.
3. Flutter: run flutter_rust_bridge codegen for `notare-ffi`, bundle
   Bravura.otf, and lay out through the core.
4. Golden images: render each fixture on all three platforms in CI and compare.
