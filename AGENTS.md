# AGENTS.md

Guidance for AI agents and human contributors. Keep changes consistent with what's
already here — match the surrounding code, and prefer deleting over adding.

## What this is

Zorite — a cross-platform (macOS / Windows / Linux) Markdown daily-journal desktop app.
Rust + [GPUI](https://www.gpui.rs) + gpui-component + SQLite. The repo is the app
(edition 2024, GPL-3.0-or-later). Its eight reusable crates live in their own repos,
`packetThrower/<crate>` (MIT, published on crates.io), and the app takes them from crates.io.

## Layout

- `src/` — the app: window, journal feed, editor wiring, SQLite (`db.rs`), import,
  settings, and the host-side renderers (`ui/`).
- The crates, each in its own repo (`github.com/packetThrower/<crate>`):
  - `gpui-bidi` — bidirectional text for GPUI: index↔x over reordered glyphs,
    logical-order row layout, and the row painter both renderers use (#66).
  - `zorite-editor` — from-scratch text editor for GPUI (the WYSIWYG markdown surface).
  - `zorite-markdown` — Markdown reading-view renderer.
  - `gpui-pdf` — page-virtualized PDF viewer (pure-Rust `hayro`, no native libs).
  - `gpui-whiteboard` — infinite pan/zoom whiteboard canvas.
  - `ratex-gpui` — LaTeX math renderer + structural editor (RaTeX engine).
  - `os-cursors` — custom mouse cursors (no gpui fork; Linux XCursor / macOS / Windows).
  - `os-spellcheck` — native OS spell-check (no deps; macOS/Windows, Linux no-op).
- `src/ui/graph/` — the graph view: a shared core (`mod.rs`) and one file per
  style. New styles implement `GraphStyle`; `style.rs` says how to add one.
- `docs/` — Astro Starlight docs site (auto-deploys on push to `main`).

## The three views

A note renders in exactly one of three views. Use these names — in code,
comments, and commits — so a search for the view name finds its implementation:

| View | What it is | Owner | Switched by |
|---|---|---|---|
| **WYSIWYG** | Live-preview *editing*: markers dimmed/hidden, headings sized, images/tables/math render inline, reveal-on-caret | `zorite-editor` with a `markdown_style` installed | `AppView.wysiwyg` on (the default; Settings → Markdown) |
| **raw** | Plain-text *editing*: the bare markdown source, no styling | `zorite-editor` with no `markdown_style` | `AppView.wysiwyg` off, while editing |
| **reader** | *Read-only* rendered markdown (clickable links, checkboxes) | `zorite-markdown` (`MarkdownView`) | `AppView.wysiwyg` off, when not editing |

The app picks the view in `day_section` (`src/ui/journal.rs`) and its
`src/ui/page_view.rs` twin; hosts wire renderers/handlers to both crates from
`src/ui/` and the `EditorEvent` subscriptions in `src/app.rs`.

**The cross-view rule:** any user-facing markdown behavior — rendering a
construct, clicking it, hover cursors — must be implemented (or knowingly
skipped) in **both** the reader (`zorite-markdown`) and WYSIWYG
(`zorite-editor`); raw is plain text by design. They are separate engines and
share nothing: a feature added to one does NOT appear in the other. This has
bitten before — links (`[[wiki]]`, `#tag`, `[text](url)`) navigated in the
reader for months while WYSIWYG silently ignored clicks (fixed in 0.4.1).
When you touch one side, grep the other for the same construct.

**Parity direction:** when the two views disagree visually, WYSIWYG's look is
the baseline — object widths and spacing (tables, code cards, body line
height 1.45) converge toward it. The exceptions: bullet-list item spacing
AND list indentation (bullet→text gap) follow the READER's roomier look.
(User-set rules, 2026-07-02.)

`zorite-editor` comments use `W1`/`W2`/`W4a–c`/`W6` milestone codes for WYSIWYG
features — the legend is in that crate's `lib.rs` top doc.

## Build, run, and the gate

```
cargo run                                            # launch the app (root bin: zorite)
cargo run --features fps                             # + gpui-fps performance HUD (dev only)
```

Before every commit, run what CI runs (`.github/workflows/ci.yml`) — these must pass:

```
cargo fmt --check                                    # or `cargo fmt` to fix
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

`cargo check` alone is **not** the gate — clippy is, and any warning fails the build.
CI also compiles on five targets (macOS, Linux x64/arm, Windows x64/arm), so every
change must stay cross-platform.

## Code conventions

- **No speculative abstraction.** This codebase has zero one-impl traits and no
  factories or config nobody sets. Climb the ladder: does it need to exist? → reuse an
  existing helper → stdlib → one line → only then new code. Don't add a dependency for
  what a few lines do.
- **Surgical diffs.** Every changed line should trace to the change you're making. Don't
  reformat or "improve" adjacent code. It's a `-D warnings` repo — leave no orphaned
  `dead_code`/`unused` behind your edit.
- **Crates stay host-agnostic.** Our crates depend on `gpui` only — not `gpui-component`,
  not the app — and run on all three platforms with no native libraries. Sibling
  dependencies are sanctioned one at a time, and there are two:
  - `zorite-editor` → `zorite-markdown`, for the shared construct **recognition** in
    `zorite_markdown::syntax` (alert kinds, table styles, heading scales, writing
    direction) — never for rendering.
  - both renderers → `gpui-bidi`, the bidi layer (#66). It is a leaf: the
    index↔x map, logical-order row layout, and the row painter that works
    around gpui collapsing a bidi row to one colour. Shared because the two
    engines have the same problem and must not solve it twice — when they did,
    they disagreed about which side a table's first column sits on.

  Keep the editor/rendering cores GUI-free where a crate already splits them
  (e.g. ratex-gpui's `editor::{model,cursor,geometry,input,latex}` are GUI-free;
  only `view` is gpui glue).
- **The app owns rendering.** Renderers in the crates are host-agnostic; the app supplies
  the concrete one (see the `MarkdownView::on_math` / `on_inline_math` wiring in `ui/`).
- **Cross-platform IO.** No `$HOME` or Unix-only assumptions — use `paths::*`
  (e.g. `paths::desktop_dir()`) and gate platform code with `#[cfg(...)]`.
- **Optional functionality sits behind a Cargo feature** so consumers can drop it
  (ratex-gpui's default-on `editor`; gpui-pdf's opt-in `markup`/`search`).
- **Chrome controls are `.small()`.** gpui-component controls in app chrome —
  settings cards, side panels, popovers, find bars, in-pane prompts — take
  `Sizable::small()`, and the settings `text_button` matches that scale (its
  per-row `nb_button` sits a notch below). Dialog bodies/footers and focal
  surfaces (the unlock screen, the page-title field) keep the default size.

## Tests

- Unit tests live in-file under `#[cfg(test)]`; cover non-trivial logic (import parsers,
  editor/whiteboard geometry, DB and link-rewriting).
- Headless UI tests of chrome flows live in `src/app/ui_tests.rs`: a real `AppView` in
  gpui's test window (`#[gpui::test]`, `VisualTestContext`), actions dispatched, keys
  simulated, state read back. `paths::data_dir` is a throwaway dir under `cfg(test)`, so
  they never open a real notebook — one dir per process, so each test takes `serial()` first.
  Add one when a chrome flow gets verified by hand.
- Live-testing the GUI: synthetic **keyboard** input does not reach a GPUI window (mouse
  does) — verify shortcuts by hand. Kill all running instances before relaunching, and
  close the app before touching its SQLite DB (it opens a real one in the platform data dir).

## Commits

Conventional commits with a scope: `fix(math): …`, `refactor: …`, `docs(changelog): …`.

## Releases

Stable = add a `## [x.y.z]` section to `CHANGELOG.md` and push an **annotated** tag
`vX.Y.Z` (no `Cargo.toml` bump — the version comes from the tag). Pre-release = a
`-suffix` tag (e.g. `v0.4.0-beta.1`). `release.yml` builds every platform; the
winget submission fires automatically when it completes on a stable tag
(`after_release.yml`, a `workflow_run` trigger — a manual
`gh workflow run after_release.yml -f tag_name=vX.Y.Z` remains as the fallback
if a run flakes). Homebrew tap + Scoop bucket bumps stay manual (version +
hashes from the release's SHA256SUMS).

**Crate descriptions and README intros** are written for a person skimming crates.io:
one plain sentence saying what the crate is and does, no internal jargon (say "custom
cursors", not "NSCursor swizzling" — the mechanism belongs in a "How it works" section),
no marketing. The docs site takes each crate's description from its Cargo.toml, so
there is one place to edit.

**Crate releases** happen in each crate's own repo, independent of app releases: bump
`version` in its `Cargo.toml`, update the README's dependency snippet, `cargo publish` in
dependency order (bidi → markdown → editor), then push a signed tag `vX.Y.Z` on the published commit and run
`gh release create vX.Y.Z --verify-tag --generate-notes --notes-file <notes>` (the
release notes are the crate's changelog), then raise the requirement in this repo's
`Cargo.toml`. The notes file opens like GPUI Kit's release notes: one sentence on what
the release is, then a `## Breaking Changes` section listing each change a caller has
to react to (a raised `gpui-pre` requirement counts), why, and a `diff` snippet of the
caller-side change, or "None."; GitHub appends the generated PR list after it. **Crates
move together:** a release of one crate raises the requirement to that exact version in
every crate that depends on it (gpui-bidi → zorite-markdown, zorite-editor;
zorite-markdown, os-spellcheck → zorite-editor), and those crates release too in the same pass, so no
published crate pins an older sibling; this repo's `Cargo.toml` then names the latest
version of every crate. To work on a
crate against the app before it's published, add a local `[patch.crates-io]` entry
(`<crate> = { path = "../<crate>" }`) and don't commit it.
`gpui` is the crates.io `gpui-pre` family, spec `"0.3"` (caret) so consumers aren't
pinned to one snapshot; each repo's `Cargo.lock` holds the exact version. The
token needs the `publish-update` scope; crates.io limits new-crate publishes to five
then one per ten minutes.
