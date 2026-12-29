# Changelog

All notable changes to blog-craft are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and blog-craft adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The canonical version lives in `pyproject.toml`; `tools/bump_version.py` keeps
the plugin manifests in lockstep, and `.github/workflows/auto-tag.yml` cuts the
matching `vX.Y.Z` tag on merge (#18).

## [Unreleased]

## [0.24.1] - 2026-12-29

### Fixed
- The writing checker now recognizes a new sentence that starts with a
  lowercase name such as `fr`. It no longer counts both sentences as one.

## [0.24.0] - 2026-12-20

### Added
- Declare intentional edits to framework files in `.blog-craft.overrides.yaml`.
  `/update` validates the declarations and shows each declared path as a
  `divergence`. It uses a three-way merge to preserve local edits and flags
  conflicts for manual resolution. Undeclared files keep the existing
  replacement behavior (#88).

## [0.23.0] - 2026-11-13

### Added
- **Writing standards: `ste`, `elements-of-style`, `plain-language`.**
  `tools/validate_writing_standard.py` checks Markdown pages against a writing
  standard, in a blog or standalone (`--default <standard>`, no blog config).
  `ste` holds STE writing rules, based on ASD-STE100; `elements-of-style` follows
  Strunk's 1918 edition (public domain) and fails only on always-needless phrases;
  `plain-language` is based on the US Federal Plain Language Guidelines and fails
  on a page average over 20 words and on "shall". Each page's standard comes from
  its front matter, else its series default, else `--default`; severities, terms
  and reasoned waivers adjust the checks. Twelve check kinds, the heuristic
  ones shipped as warnings; `standards/README.md` documents the schema.
- **`/apply-writing-standard` and the `fact-keeper` agent.** The skill rewrites
  Markdown pages to a standard, language only, in batches of 3 to 5 in one session.
  Each batch runs the checker with the new `--preserve-from HEAD`, which fails when
  fenced code, inline code, link targets or prose numerals differ from the committed
  page (an anchor updated to a renamed heading passes). `fact-keeper`, read-only, gets
  only the original and the rewrite and marks each fact kept, changed, lost or added.
- **Blog config keys for writing standards (config v7, no bump).** A series may
  set `writing_standard: <name | none>`, and `quality.writing_standard` takes
  `enabled`, `severities` (`<check>` or `<standard>.<check>`: fail | warn | off)
  and `terms`. `validate_config.py` refuses an unknown standard or check;
  `docs/CONFIG.md` §15 documents the keys, the resolution order and the waivers.
- **Blog wiring.** `/blog-post` and `/post-rewrite` load the post's resolved
  standard while drafting and run the checker in their gate step;
  `scripts/batch-gate.sh` runs it after the educational gate; the shipped CI adds
  a "Validate writing standard" step when `quality.writing_standard.enabled` is true.
- **Materialized copies.** A blog gets the checker at
  `scripts/validate_writing_standard.py` and the standards at
  `scripts/writing-standards/`, byte-identical to the plugin's (mirror-tested).

## [0.22.7] - 2026-10-12

### Fixed
- **`series[].key` must be a slug, unique, with at most one papers series
  (#68).** `validate_config` only checked that `key` was present, but the key is
  `content/docs/<key>/` and an unquoted word in the shipped CI's papers glob:
  `key: ""` rendered `content/docs//*/index.md`, a key with a space split into
  two shell words. Two `content_type: papers` entries were silent —
  `scaffold-paper.sh` and `validate_papers` took the first, the CI template the
  last. All three are now config errors, and the template takes the first
  non-empty papers key, so an unvalidated config degrades to the default
  instead of to `<no value>` (a bash redirection).
- **The glossary never marks inside a hand-written `<pre class="mermaid">`
  (#68).** The scanner excluded the `<pre>` tag but not its content, so diagram
  source read as prose and a marker there broke the diagram exactly as one in a
  `papers/landscape` body did. It is now an opaque region in the same seam, so
  `validate_glossary` also names a marker already inside one. A plain `<pre>`
  stays markable.

### Added
- **`features.glossary.opaque_body_shortcodes` (#68).** A blog that ships its
  own renderer-source shortcode (Vega, PlantUML, a mermaid wrapper) lists it
  here; its body is never marked and an existing marker in it fails CI. Merged
  over the shipped list, which stays the floor. Optional; no schema bump.

## [0.22.6] - 2026-10-12

### Fixed
- **`scaffold-paper.sh` honours `site_dir` (#79).** It rooted the paper bundle
  at the config's directory and never read `site_dir`, so on a blog whose Hugo
  site is a subdirectory (config at the repo root, `site_dir: blog`) the bundle
  landed in a top-level `content/` that Hugo never sees — reported as success,
  with a path that looked right. The bundle now lands at
  `<site_dir>/content/docs/<papers-key>/NN-slug/`; the dossier is unchanged,
  since `dossier_dir` is config-root-relative by contract. The printed bundle
  path is the one actually written.

## [0.22.5] - 2026-10-12

### Fixed
- **The mermaid syntax gate no longer flags edges to subgraphs (#74).** Rule R1
  rejected any edge whose endpoint is a subgraph id as "dead on render". Mermaid
  flowcharts accept those edges, and every form R1 rejected renders a sized
  diagram in real mermaid 11.16.1. R1 is removed. On frank it was the source of
  all 50 findings across 84 files, so a `GATE DISABLED … would report N
  finding(s)` count from an older version may have been entirely R1; it is not
  a backlog to clear. A browser test now renders each former-R1 form next to a
  real syntax error.
- **The mermaid width gate says which host measured it (#75).** Widths are text
  metrics, so the same diagram measured 1395px on macOS Chrome (OK) and 1414px
  on ubuntu-latest (FAILED). Every verdict now names the browser build and
  OS it was measured on, and failures say that another host can differ.
  A diagram within `--margin` percent under the budget (default 3) passes with a
  non-blocking **NEAR BUDGET** warning, so a local pass with no warning predicts
  a CI pass. The blocking budget is unchanged.

## [0.22.4] - 2026-10-10

### Fixed
- **`tools/migrate_config.py` no longer rewrites the whole `.blog-craft.yaml`
  (#73).** It round-tripped the operator-owned config through
  `yaml.safe_load` -> `yaml.safe_dump(sort_keys=True)`, deleting every comment
  (load-bearing warnings included) and alphabetising every key: a two-key
  migration became a ~500-line diff. Migrations still run on a plain dict; the
  result is rendered with ruamel.yaml and the operator's original lines are
  spliced back for every key the migration left alone, so only migrated keys
  change. On frank's config, v2 -> v7 now removes exactly the two lines the
  ladder rewrites. **New dependency: `ruamel.yaml`** (pyproject, and the unit
  venv in `tests/run-unit.sh`).
- **`/update` no longer deletes operator rules from `.gitignore` (#83).** It
  was classed `framework`, so every `--apply` replaced it and silently dropped
  additions like `*.bak` and `.DS_Store`. It is now `merged` (3-way, like
  `assets/css/**`): operator lines survive, new shipped lines are delivered,
  and a genuine clash surfaces as a conflict that leaves the file untouched.

## [0.22.3] - 2026-09-23

### Fixed
- `scripts/install.sh` now writes `lastUpdated` into its
  `known_marketplaces.json` entry. It replaced the entry with only `source` and
  `installLocation`, and Claude Code's `/plugin` then rejected the whole
  registry ("Marketplace configuration file is corrupted:
  derio-net--blog-craft.lastUpdated: Invalid input"). Same fix as
  derio-net/super-fr#573.

## [0.22.2] - 2026-09-13

### Added
- Reader experience: `{{< reader-topics >}}` renders a tiled `/topics/` index
  (layer colour chips when the blog has a layer palette, live article counts);
  a series entry in `data/reader.yaml` may carry `image:` for an image tile on
  the home page; a top-level section outside `docs/` gets its own site banner
  from `assets/images/banner-<section>.png`. Lifted from the first consumer
  (derio-net/frank#787).

### Changed
- Reader experience: every post shows its cover. 0.22.0 hardcoded no cover for
  the `operating` series; that is now the operator's choice via
  `features.reader_experience.coverless_series` (default: none).

## [0.22.1] - 2026-09-11

### Fixed
- **A mistyped `--config` or `--blog` no longer arrives as a stdlib traceback
  (#59, found by its own post-merge Test Plan).** #59 fixed the case where a
  relative path *existed* but was resolved against the wrong directory. It left
  the step before that: a path that does not exist never reaches the renderer,
  so `yaml.safe_load(open(config))` raised `FileNotFoundError` and the operator
  got a traceback pointing into the stdlib. `update.py` now checks both paths
  up front and exits 2 naming the **resolved** path *and* the directory it was
  resolved from, since "a relative argument is not resolved where you assumed"
  is the whole subject of #59. Salvaged from #77.

## [0.22.0] - 2026-09-05

### Added
- Optional reader experience (`features.reader_experience`, default off) with
  curated home and topic layouts, compact article headers, reading and evidence
  metadata, share images, and accessible controls. Ships as one gated feature
  bundle: a blog that does not enable it materializes none of its layouts,
  scripts or assets, and keeps Hextra's own `docs/single.html`.
- Opt-in published-page catalog (`content-index.json`), `llms.txt`, and rendered
  Markdown exports with canonical links, code, tables, glossary definitions,
  references and digests (`agent_exports`, requires `enabled`).
- A production build helper (`scripts/build-site.py`) and publication-boundary,
  export-fidelity and feature-gating tests.

### Changed
- The generated `hugo.toml` pins the mermaid bundle (`params.mermaid.base`,
  11.16.1). Hextra fetches `mermaid@latest` at build time, and mermaid 11.17
  changed flowchart layout enough to fail the width gate on unchanged diagrams
  (frank#787). Bump deliberately and re-run the layout gate.

### Fixed
- Home RSS lists the `docs` section (`params.rss.sections`); Hextra's default is
  a `blog` section no blog-craft blog has, so the feed was empty.
- Responsive images declare viewport sizes; reader article covers load eagerly.
- On reader blogs, editorial update dates resolve from `last_updated` (then
  `lastmod`, `date`) without implying verification; the `last-updated`
  shortcode prints that key as a date either way.
- A series without a `description` bootstraps again (the series index used
  `quote` on the missing value).


## [0.21.1] - 2026-08-15

### Fixed
- **A gate read that FAILS in `tools/bootstrap-render.sh` no longer looks exactly
  like an unset feature flag.** Every `features.*` / `content_types.*` gate asks
  the renderer a question with three possible answers — the key is present, the
  key is absent, or *the renderer never ran at all* (compile error, missing
  `go.mod`, no toolchain, `go run` contention, disk pressure) — and
  `2>/dev/null || echo false` collapsed the last two into "absent". A renderer
  that could not run therefore took every default **silently**, so a bootstrap
  carried on and produced a **partial blog** with no error text anywhere,
  surfacing much later as a missing file. Exit codes cannot tell the two apart
  (`go run` reports both as 1) and neither can an empty stderr (`go run` writes
  its own `exit status 1` line, and `go: downloading …` chatter even when it
  succeeds), so each gate now matches the renderer's **own sentinel**: an absent
  key takes its documented default exactly as before, and anything else aborts
  with the renderer's output quoted verbatim. The observable change is that this
  failure is now loud, and happens before anything is written. **No default
  changed** — nine gates, `features.mermaid_view` still ON when its key is absent
  and the other eight still OFF, each pinned by a whole-line assertion in
  `tests/unit/test_bootstrap_render_gates.py`. `render-template --has` now names
  the absent key on stderr (exit status unchanged), so the two presence-only
  gates can make the same distinction.

## [0.21.0] - 2026-08-03

> **Nothing in this release changes an existing blog's composed cover prompts.**
> The sticker capability is off unless a blog asks for it, and the two engine
> knobs it adds are absent by default. `tests/unit/test_image_compose.py` — the
> cover-composition regression guard — passes **unmodified**. What *is* new
> behaviour is declared under **Changed**, including two silent failures made
> loud and two accepted divergences from the private implementation being
> retired: "no behavioural changes" means no *undeclared* ones.

### Added
- **Die-cut sticker sheets, generated by the same engine as covers
  (`features.stickers`, default OFF, config schema v7).** One blog carried a
  474-line private fork of `generate-images.py` for its sticker set — a second
  prompt-composition engine that had already drifted from the shared one, so
  every engine improvement landed on one side only. The fork is now portable
  data: six namespaced `sticker_*` layers, a `sticker` composition order, and 18
  entries in a dedicated `features.stickers.prompts_file`, composing prompts that
  are **byte-identical** to the pre-port ones (18 goldens derived from the
  private script's own `compose_prompt()`, asserted through the shipped engine —
  `tests/unit/test_stickers_golden.py`). Two scripts ship into
  `<site_dir>/scripts/` when the flag is on, and *nothing* when it is off:
  `generate-stickers.py` (a CLI-preserving shim: `--list`, `--only`, `--out`,
  `--dry-run`) and `build-sheets.py` — the only genuinely new code, and the only
  print-resolution layout in blog-craft. Sheets are A4 at exactly 300 DPI with a
  centred 3×3 grid, and the DPI is written **into** the PNG so printing at 100%
  maps the page 1:1 and the keyline stays a literal cut path. Page pixels are
  **derived**, never configured — `round(mm / 25.4 * dpi)` per axis, which is
  exactly `2480×3508` for A4 at 300 (verified against the shipped artifact's
  `IHDR` and its `pHYs 11811`); an explicit pixel key would let `size: a4` and the
  pixels disagree. `grid` is honoured rather than decorative (it also sets `pos`'s
  valid range), an unknown `size` is a hard error rather than a silent fallback to
  A4, and the filename prefix comes from `project.name` so the shipped script is
  not one blog's shape. No Hugo surface at all — no page, shortcode, gallery or
  CSS: a sticker set is a private **print** asset. `migrations/006_to_007.py`
  seeds `features.stickers: {enabled: false}` for existing blogs and leaves an
  explicit `true` alone. See `docs/CONFIG.md` §13.
- **`_template` on a layer — a structural prose frame (`compose.py`).** A dict
  layer may declare `_template: "… {} …"`, applied to whatever the layer resolved
  to (a table hit or a free-form passthrough). It exists because the sticker mood
  was a code-level `f"Frank's expression: {mood}."` with no expression in config,
  and baking the prefix into 18 entries would let a 19th silently omit it. A layer
  resolving to `""` stays `""`. The validator requires exactly one `{}` and **no
  other brace anywhere** — stricter than "one placeholder", by policy, so a frame
  has one obvious spelling and can be emitted mechanically; `{0}`, `{name}`,
  `{:>10}` and the `str.format` escapes `{{`/`}}` are all rejected even though
  they format fine. Prose containing braces is *not* a hazard: only the template
  is parsed. **Never put `_template` on a shared layer whose values are already
  complete sentences** — it would double-frame every cover composing through it,
  silently; `validate_config.py` additionally rejects an order token `X[y]` whose
  layer `X` declares a frame, because that path is deliberately unframed and the
  two spellings are otherwise indistinguishable in config.
- **`--out <dir>` — a non-destructive generate mode for `generate-images.py`.**
  A data-loss guard, not a convenience flag: the engine writes the last variant
  straight to the entry's `output:`, while the sticker workflow is *generate
  candidates, eyeball them, copy a winner over the master by hand*. Porting the
  stickers as ordinary entries would have overwritten the curated masters the
  whole print workflow exists to protect. Under `--out` the entry's `output:` is
  never written (its parent directories are not even created), `post_process` is
  skipped (its steps target the *published* asset), and a `DIR` that would alias
  any selected entry's `output:` — including through a symlink or a hard link —
  **refuses the whole run** before the first API call, because a path-shaped
  promise is not a guarantee. Filenames are the **basename of the entry's
  `output:`**, with *every* member of a colliding group renamed
  `<key>-<basename>` when two or more selected entries share one: `<key>.png`
  would have lost the established `sticker-<key>.png` naming the runbook depends
  on, and the bare basename alone would have collapsed **85 of 91 cover entries**
  (all ending `/cover.png`) into a single file. The decision is a function of the
  selected set, not of iteration order. `--dry-run` names the `--out` destination
  rather than the `output:` path it will never touch. Generalises usefully to
  covers: "preview without clobbering the shipped one".
- **`image.fallback_model` and `image.timeout_ms`.** The retired script retried a
  second model on any exception and capped HTTP at 120 s — the fallback exists
  precisely because the primary is a *preview* model. Both are now engine-wide and
  both are absent by default, so a blog that sets neither generates exactly as
  before. The fallback is attempted when the primary raises **or** returns a
  response with no image part, and it adds a retry without ever softening a hard
  failure: if every configured model raises, the last exception **propagates**
  (with no fallback set, the single attempt propagates unchanged). An image-less
  response stays a soft failure (`rc=1` for that key, nothing written), and the
  mixed case — primary raises, fallback answers imagelessly — propagates the
  primary's exception rather than reporting "the model declined" for what was a
  transport or auth error. Each attempt logs its model **and the exception type**,
  since many SDK exceptions have an uninformative `str()`.
- **`tools/migrate_stickers.py` — the one-time transform `/update` cannot do.**
  `/update` skips `content` by design, and a private sticker set is almost
  entirely content: the prose file, the curated masters, the built sheets, the
  README. This blog-craft-side tool (never shipped into a blog) reads the legacy
  file, writes the new prompts file, **prints two fragments** — the sticker layers
  and the `sticker` composition order — for the operator to **merge** into the
  `image.layers:` and `image.composition_orders:` mappings their config already
  has, and under `--move-assets` `git mv`s `images/` and `sheets/` — refusing
  rather than clobbering when a destination exists, and validating both directories
  before moving either, so a conflict cannot leave a half-migrated tree. It never
  edits `.blog-craft.yaml`: silent config surgery is how #60 happened. **Neither
  fragment carries an enclosing `image:`, `layers:` or `composition_orders:` key**,
  and that is a data-loss guard rather than a formatting choice: a fragment rooted
  at `image:` is *destructive to paste*, because YAML duplicate keys are last-wins
  and a second `image:` deletes every cover layer and cover order the first one held
  — measured against the real consumer config, `image:` left holding 2 of its 11
  keys, with `validate_config` reporting no errors and the only symptom an
  empty-prompt WARN on all 90 covers at exit code 0. With no structural key there is
  nothing to duplicate, and a mis-placed paste fails to parse instead. The residual
  surface is leaf names — one order name, at most seven layer names — each WARNed
  when the config already defines it. The layers fragment
  emits `clothing: {}` **only when the target config has no `clothing` layer** —
  emitting it unconditionally would destroy a populated one, because PyYAML takes
  the last of duplicate keys silently and a cover selecting `building[dirty]`
  would then lose its clothing sentence *entirely* (~85 of 90 covers in the blog
  being migrated); when the layer exists the key is omitted and the tool
  **checks**, through the shipped `resolve_layer`, that the existing layer still
  returns every sticker's prose unchanged. It never emits a bare `mood:`, warns
  about any emitted key the config already defines, and refuses an empty
  `clothing`/`mood`/`scene` (the legacy join did not filter empty sections while
  `compose()` does, so a blank field would quietly compose one section fewer), a
  duplicate sticker key, a configured path escaping the blog root, and a
  `prompts_file` that resolves to the legacy source itself — writing there would
  destroy the only copy of the prose being migrated.
- **`/update` retires the two private script copies.** New
  `manifest.legacy_dests` rows map `scripts/build-sheets.py` and
  `scripts/generate-stickers.py` to their `_private/` predecessors. Both are
  `framework`, so the planned action is **`replace`**, not `relocate`:
  blog-craft's copy wins, the private one is unlinked, and any local edits to
  those two scripts are discarded — deliberately, since the port supersedes them
  (only `merged`-class files preserve operator edits). The **private directory
  itself survives** the update while it still holds content; emptying it is the
  operator's own last step. A blog that never had those paths has no legacy side
  to find, so nothing is relocated and nothing is deleted; with the feature
  disabled the scripts are not even staged.

### Changed
- **A duplicate `(sheet, pos)` in the sticker prompts file is now a hard error
  naming both stickers and the cell.** This **is** a behaviour change against the
  code being retired, which did `sheets[sheet][pos] = key` — last-wins, so one
  sticker silently vanished from a page the operator *prints and cuts*: paper, ink
  and manual cutting spent on a sheet with a hole in it, with no warning
  anywhere. It is an *unobservable* change for the data being ported: those 18
  stickers occupy 18 distinct `(sheet, pos)` pairs (measured, and pinned by a test
  that builds both sheets from the real vendored placements). The same `pos` on a
  different sheet stays legal. `pos` outside the grid, and a missing image for a
  placed sticker, were already errors; this closes the last silent hole in that
  class.
- **An entry whose composed prompt is empty now prints a `WARN` naming the key
  instead of being skipped in silence.** Pre-existing behaviour on the **cover**
  path as well as the sticker one: an unresolvable `composition.order` — e.g. a
  bare `sticker` where the engine matches only `composition_orders[sticker]` —
  composes an empty prompt, and the entry dropped out with **no output and exit
  code 0**. Measured during this work: all 18 stickers, nothing generated, a
  successful-looking run. **The exit code is deliberately unchanged**: an operator
  may have a legitimately empty entry, and making it non-zero would be a real
  behaviour change on the path every blog takes. Loud, not fatal.
- **Two accepted divergences in the sticker regen workflow, declared rather than
  hidden.** (1) The **run-level contact sheet** — one sheet per run across the
  keys generated, written to `<out>/contact-sheet.png` whenever at least two keys
  succeeded — is built by the shim, not the engine, because the engine's sheet is
  per *key* across that key's variants and only fires on `--count > 1`, which a
  one-image-per-key sticker run never reaches. Its column count and tile width are
  the originals (`cols=5, tile_width=420`), but its **layout** is blog-craft's
  (label at the top of a fixed tile) rather than the private helper's
  (aspect-preserving thumbnails, label in a strip along the bottom): that helper
  was deleted by the consumer's own cutover and cannot be run, the artifact is
  review-only, and reconstructing a layout from decompiled bytecode would be a
  poor foundation. Because that tile is *fixed*, its **height** is passed too
  (`tile_height=420`, square): stickers are `aspect_ratio: '1:1'` and the 260
  default fitted a 230×230 thumbnail into a 420×260 tile, spending ~45% of every
  tile on white — on the one artifact that exists to be looked at. For square
  subjects a square tile is also what the retired aspect-preserving helper
  effectively produced. The engine's per-key sheet is unchanged. (2) **`regen/`
  moves.** The private script resolved `--out` against its own directory
  (`blog/_private/<dir>/regen/`); the shipped script lives at
  `<site_dir>/scripts/`, so a relative `--out` now resolves against the **config
  root** — `<repo>/regen/` by default. That is a runbook change; pass
  `--out blog/_private/stickers/regen` to keep the old location.
- **`generate-stickers.py --dry-run` prints the FULL composed prompt.** The
  private version truncated at 300 characters, which is why its goldens had to be
  derived from `compose_prompt()` rather than from its CLI. The truncation was a
  defect and is not preserved.
- **`--count` is deliberately not exposed on the sticker shim** (the retired
  script had none). Use `generate-images.py --count` for a curation run, with
  `image.curation.archive_cap` raised to at least `N` — see the fix below.
- **`generate-stickers.py` exits non-zero when a key fails.** The retired script's
  `main()` returned `None` on every path that reached the end, so a run where three
  of eighteen stickers failed still exited **0** — it printed `Failed: [...]` and
  said nothing a script could branch on. The shim returns the engine's own exit
  code. A strict improvement, and *observable*: a wrapper or CI step that treated
  the old exit code as "the run happened" now sees a partial failure. The `Done:
  n/N` and `Failed:` lines are unchanged.

### Fixed
- **`curation.archive_cap` pruned the variants of its own `--count N` run.**
  Pre-existing, and on the **default cover path**, not the sticker one:
  `write_archive_entry` applies the FIFO cap on every call, so a `--count N` run
  with `archive_cap < N` deleted its own earlier variants while still in flight —
  after which the contact sheet opened files that no longer existed and the run
  died with `FileNotFoundError` inside PIL. It survived in practice only because
  the variant the `output:` write reads is the newest and therefore never pruned.
  The variant list is now filtered to files that still exist, with a warning on
  stderr naming `archive_cap`, and the run proceeds with the survivors.
- **Sticker generation in the consumer blog had been broken since its own cutover
  to blog-craft, not merely duplicated.** Its `generate-stickers.py` imported
  `lib.contact_sheet` at module level, and that file was deleted by the cutover
  commit — so `ModuleNotFoundError` fired before argument parsing and not even
  `--list` worked. `build-sheets.py` did not import it, which is why the breakage
  went unnoticed: the visible artifact still rebuilt from already-generated
  images. The baseline for "no behavioural changes" is therefore the composition
  rule **as written in its source** — intact and fully readable, and what the 18
  goldens pin — not the runtime behaviour of a script that crashes.

### Documentation
- `docs/CONFIG.md` gains **§13**: every `features.stickers` key with its default,
  the default-OFF rationale, the derived page geometry and why it is not a linear
  scale, the sticker composition order with the border-after-scene note, the
  `_template` directive with the do-not-share-a-layer warning, the placement
  guards, the `--out` contract, the two reliability knobs, and the adoption
  runbook. `image.fallback_model` / `image.timeout_ms` are documented in the
  `image` block, and the document is corrected to **v7** — its title, its sample
  and its accepted-versions line were all stale at v6.
- `MEDIA-GUIDE.md` gains a short "Sticker sets" note: the two scripts, the
  pick-a-winner-then-copy flow, and print at 100%.

## [0.20.0] - 2026-07-29

### Fixed
- **`/blog-post` no longer corrupts the prompts file it appends to (#65 item 1).**
  `blog-post-create.sh` wrote the new entry with `>>` at a hard-coded two-space
  indent, having never read the file's own `images:` sequence indentation. A
  sequence at **column 0** — valid YAML, and what `bootstrap` plus 88 prior
  entries produced in the reporting blog — took the appended `  - key:` as a
  continuation of the previous entry's mapping, and the file stopped parsing:
  `expected <block end>, but found '-'`. The scaffolder exited **0**. Nothing
  re-read what it wrote, so the failure surfaced later, from a different tool
  (`generate-images.py`, which every subsequent run of the whole image pipeline
  goes through), against a ~1900-line file the operator then had to repair by
  hand. A file with no trailing newline was worse than that: the appended entry
  was swallowed into the previous entry's `scene:` block scalar, so the file
  still parsed, still held one entry, and would have generated the wrong image
  for the wrong key with nothing anywhere to say so. The append now goes through
  the new `tools/prompts_append.py`, which detects the file's own sequence
  indentation, re-indents the entry block (shifting continuation lines by the
  same delta, so block scalars survive), ensures a newline at the seam (leaving
  trailing blank lines alone — in a `|+` kept block scalar they are content),
  writes the result to a sibling temp file and **`os.replace`s it into place**, and
  then **re-reads the bytes from disk to verify**: the file must load, `images`
  must still be a list, it must have grown by exactly one entry, and that entry's
  `key` must be the new key. The swap is what makes "leaves the file
  byte-identical" true rather than aspirational — a plain truncate-then-write turns
  a short write (ENOSPC, disk quota, `RLIMIT_FSIZE`, SIGINT) into a truncated
  ~1900-line file whose original bytes existed only in the dying process's memory.
  Any failure — including a failed write, which now reports instead of
  tracebacking — restores the pre-append bytes (atomically too) and exits 2, so a
  refused append leaves the file byte-identical and image generation never runs on
  it. That verification is what turns this whole class of bug from silent into
  loud, independently of the indentation fix. Four consequences of swapping a file
  instead of writing into it are recorded rather than fixed (`tools/prompts_append.py`
  docstring): a `chmod 444` entries file is now modified successfully and a writable
  one in a read-only directory now fails (a rename is governed by *directory*
  permission), `os.replace` breaks hardlinks, and the rename is not crash-durable —
  the temp file is fsynced, the directory is not. None of them can lose the original
  bytes, which is the property the swap exists for. Every file the helper reads is read
  as explicit UTF-8: the composed `description:` always carries an em dash, so a
  locale-dependent read failed the append under `LC_ALL=C` — and, in the
  `output-style` path, silently answered `output_dir` for a bundle-style blog,
  putting the cover where Hugo's page resources never look. Detecting the
  indentation was chosen over the issue's own suggested load-append-dump:
  `yaml.safe_dump` over a real entries file reflows every block scalar, re-quotes
  every string and reorders keys, so the scaffolder would have stopped corrupting
  the file and started rewriting it.
- **A refused append no longer leaves a half-scaffolded post behind.** The page
  bundle is written before the entry is appended, so any refusal exited 2 with
  `content/docs/<series>/<NN>-<slug>/index.md` already on disk and no matching
  entry — an operator had to know to go and delete it. `prompts_append.py check
  --file` now answers "would an append be accepted?" without writing anything, and
  the scaffolder asks it before it creates the bundle: the scaffold is
  all-or-nothing. It answers by *performing* the append — reading the file,
  resolving the sequence indent, re-indenting the real entry block, concatenating,
  parsing and verifying — and simply not writing the result, so it cannot accept a
  file the append then refuses. (It could: sharing only the refusal predicates left
  `check` blind to the indent resolution and the verification, so a flow-style
  `images:` value and a quoted `"images":` key passed `check` and were refused by
  `append`, with the page bundle already on disk.) Three layouts an end-of-file
  append cannot be correct for are refused up front, each named accurately instead
  of surfacing as `expected <block end>, but found '-'`: a **top-level key after the
  `images:` sequence** (`images:` must be the last one — it is the only documented
  one), a **second document or a `...` document-end marker**, and a **flow-style
  `images: [...]` value**, which no appended line can extend. That question is put
  to PyYAML's own parse rather than to the columns, so an entries file whose content
  legally continues at column 0 — a `description:` or a `tags: [...]` list an
  operator wrapped by hand — is ordinary content and not a "trailing top-level key",
  and a quoted `"images":` is the same key as `images:`.
- **The entry key is validated wherever it came from, and so is `<number>`.** The
  guard admitted `1.5`, `123`, `0x1f`, `no`, `on`, `y` — all plain slugs, all emitted
  bare, all read back as a float/int/bool rather than the key that was asked for. The
  append verification then failed with a message about the *prompts file*, blaming the
  file for the caller's value. A key now needs at least one letter, must not be one of
  the YAML 1.1 boolean/null words, and must not look like a date; the check runs on the
  **resolved** key, so `<series> <number>` of `2026-07 27` (key `2026-07-27`, retyped by
  YAML to a date) is refused too, and the error names whether the value came from
  `--key` or from `<series>-<number>`. `<number>` itself must be the 2-3 digits the
  skill documents: a non-numeric one used to reach the frontmatter heredoc as
  `weight: $WEIGHT` and die under `set -u` with `WEIGHT: unbound variable`, exit 1,
  page bundle already written.
- **A scaffolded post now actually appears in its own series overview (#65
  item 2).** `{{< series-index >}}` is page-derived from frontmatter `series`, and
  the scaffolder emitted a fixed field list that never included it — while Step 8
  of `skills/blog-post/SKILL.md` promised the overview "lists the new post
  automatically". The post simply was not in the index, with no error and nothing
  missing from the page itself; the promise in the skill was the reason nobody
  went looking. Frontmatter now always carries `series: ["<series>"]`, and the
  skill says the overview lists the post *because* of that field rather than by
  magic.
- **The entry `key` and cover `output:` defaults stop ignoring the blog's own
  conventions (#65 item 3).** Both were hard-coded — `<series>-<number>` and
  `<image.output_dir>/<key>-cover.png` — with no override for `key` at all. A blog
  keying entries `ops-30-silent-failure` or keeping covers inside page bundles got
  a scaffold unlike its other 88 entries, silently, on every run. `output:` is now
  detected from the entries the file already holds (bundle-shaped covers →
  `<site_dir>/content/docs/<series>/<NN>-<slug>/cover.png`, otherwise
  `output_dir`, and `output_dir` when the file has no entries); `--output` still
  wins. Every blog in the field keeps the default it had.

### Added
- **`--layer <code>` and repeatable `--tag <t>` on `blog-post-create.sh`, and a
  `/blog-post` step that asks for both.** The frontmatter is now, in convention
  order: `title`, `series`, `layer?`, `date`, `draft`, `tags`, `summary`,
  `weight`, `reader_goal?`, `diataxis?`. `--layer` is validated against the blog's
  own `series_index.layers[].code` registry and an unknown code errors naming the
  valid ones. Omitted on a blog that declares layers → a greppable `layer: TODO`
  plus a stderr warning (an unmatched code renders exactly like no layer, so the
  placeholder is inert, not broken); omitted on a blog that declares none → no
  `layer` key at all, because that blog does not use layers. With no `--tag`,
  `tags: []` carries a `# TODO: add tags` **comment** rather than the sibling
  scaffolders' literal `tags: ["TODO"]` — those emit `draft: true`, this one emits
  `draft: false`, so a placeholder tag here would publish a bogus taxonomy term on
  the next build. A comment cannot.
- **`--key <key>` — an explicit override, deliberately not a detection.** The
  reporting blog's `ops-30-silent-failure` needs an `operating` → `ops`
  abbreviation that exists in no config field (`series[]` carries
  `{key, title, description, content_type}` and nothing else), so any detection
  would be guesswork applied to the one field that *names* the entry. Instead
  `skills/blog-post/SKILL.md` Step 8 now tells the agent to read an existing entry
  in the blog's prompts file and pass `--key` when the convention differs —
  without that step the flag would exist and never be used.
- **Glossary `rendered_text` — one abbreviation, two expansions (#65 item 4).** A
  registry key is an identifier and must be unique, so two senses of `GC` could
  not both be defined. An entry may now declare the text it *renders* as
  (`GC_GOATCOUNTER:` + `rendered_text: GC`), resolved by one precedence chain in
  both surfaces: **call-site argument 1 › `rendered_text` › the key.** `abbr.html`
  uses it in the `<abbr>` body **and** the `aria-label`, which leaked the raw key
  before; `glossary-index.html` renders it instead of the key, which leaked any
  disambiguating suffix onto the page, and now sorts on the resolved display text
  with the key as tiebreaker so the two senses sit adjacent instead of being
  separated by an identifier the reader cannot see. The key remains the identifier
  everywhere it matters — lookup, panel `id`, CSS anchor name — so two senses on
  one page get two anchors and #49's placement fix is untouched.
  `validate_glossary.py` type-checks the field (non-empty, quote-free string —
  a quote would break the shortcode an author copies it into) and **never** reports
  two entries for sharing one; that is the feature. `data/**` is `content`-class,
  so the field is purely additive to a file blog-craft does not own and no
  migration is owed. Documented in `docs/CONFIG.md` §9, with the honest half in
  `skills/glossary/SKILL.md`: `glossary_apply.py` matches literal prose tokens, so
  it can only ever auto-mark the **default** sense — a bare `GC` in a post becomes
  Garbage Collection, and the second sense must be marked by hand.
## [0.19.0] - 2026-07-29

> **The mermaid width gate lands BLOCKING, with no baseline and no allowlist.**
> This is a deliberate operator decision, not an oversight: a baseline would let
> the backlog sit forever, so the gate is set to *"force a focused effort to fix
> them."* **Expect red CI on your first build after adopting this release** —
> measured against frank's live site, **35 of 203 diagrams** exceed the default
> 1400px budget. Three ways forward, in order of preference: fix the diagram
> (split it, shorten labels, `LR` → `TD`), waive that one diagram in its own
> source with `%% blog-craft: wide-ok — <reason>`, or raise/disable the budget
> with `quality.mermaid_max_width` (`0` disables — and says so loudly in the log).

### Added
- **Mermaid diagrams render at their authored size, in a framed scroller
  (`features.mermaid_view`, default on).** Mermaid's `useMaxWidth` shrinks every
  SVG to fit Hextra's content column, which is capped at **672px on every
  viewport** — a 2139px diagram rendered at **31% scale**, painting 14px labels
  at 4.4px. It was not a wide-screen problem: a 4K panel got the same 31% as a
  laptop. Diagrams now render full size inside a horizontally scrollable, framed
  block — the way a wide table behaves — with two independent scroll affordances,
  because one is not enough: a persistent scrollbar (macOS overlay scrollbars
  paint *nothing* at rest — measured `offsetHeight - clientHeight` 0 → 9px once
  `-webkit-appearance: none` is set) and self-cancelling scroll shadows that
  invert with the theme. The container is keyboard-focusable (`tabindex="0"` via
  a `render-codeblock-mermaid.html` override), since a scroller only a trackpad
  can reach fails WCAG 2.1 SC 2.1.1. Pure CSS, so it survives the dark/light
  re-render that resets `innerHTML`. Config surface goes to **schema v6**;
  `migrations/005_to_006.py` adopts existing blogs through `/update`, and
  `features.mermaid_view: false` restores the previous rendering. See
  `docs/CONFIG.md` §12.
- **A blocking diagram-width gate (`quality.mermaid_max_width`, default
  1400px).** Rendering at authored size makes a wide diagram legible; it does not
  make it *followable*. `scripts/validate_mermaid_layout.mjs` runs after `hugo`,
  measures every diagram in the **built** site with the site's **own** mermaid
  bundle, and fails CI on anything over budget, naming page, block index,
  measured width and overage. 1400 is ~2× the 672px column: more than two
  column-widths of scrolling cannot be held in the reader's head. It measures
  rather than guesses — width is read from the rendered SVG's inline
  `max-width`, the same value the stylesheet keys off, so gate and renderer
  cannot disagree. Zero npm dependencies: Node 22's global `WebSocket` drives
  preinstalled headless Chrome over CDP, so no `package.json`, no `npm install`,
  and no supply-chain surface is added to any adopting blog. Because it reads
  built HTML rather than markdown, it also catches shortcode-emitted diagrams
  that no markdown scan sees — which is where the original breakage actually was.
- **Width-first diagram guidance.** `skills/educational-writing` now defaults to
  `flowchart TD` and reserves `LR` for short, genuinely left-to-right pipelines,
  grounded in a render of all 182 markdown-fenced diagrams in one blog (median
  873px, p90 1622px, max 2394px against a 672px column). Stated as a strong
  default rather than a rule, because the data says direction *predicts* width
  without determining it: every sampled `LR` diagram overflowed (4/4), but one
  `TD` diagram still measured 1895px. No mechanical rewrite of existing diagrams
  — the gate reports, authors fix.

### Changed
- **A disabled diagram gate now says how far behind it is.** Previously
  `quality.mermaid_syntax: false` printed a neutral line and exited 0 —
  indistinguishable from a pass in an Actions log, which is how a 50-finding
  backlog shipped unreported. `validate_mermaid.py` now **always scans**, and
  when disabled prints `GATE DISABLED (quality.mermaid_syntax: false) — would
  report N finding(s) across M file(s) checked` plus every finding, still exiting
  0. The new width gate behaves the same way at `mermaid_max_width: 0`: it lists
  the diagrams it did *not* measure, and invokes no browser. **This is a visible
  behaviour change for any blog that had these gates switched off and saw a quiet
  pass** — the build still goes green, the log no longer pretends there is
  nothing there.

## [0.18.1] - 2026-07-28

### Fixed
- **The actionable-section check rejected the headings it exists to find.**
  `_ACTIONABLE` anchored its verbs as `\bverify\b` / `\brecover\b`, which cannot
  match the inflected forms writers actually use — so `## Verifying the
  Bootstrap` and `## Recovery Path` both failed the gate, as did `## The Smoke
  Test`, `## Troubleshooting` and `## Diagnosis`. The unit test hid it by only
  ever passing the bare imperative ("Verify", "Recover"), the one form headings
  rarely take. Measured on a real 83-post blog: 34 posts failed the gate and
  **27 already carried such a heading** — so acting on the validator's output
  would have meant renaming good prose to satisfy a regex. Verb stems
  (`verif\w*`, `recover\w*`) now replace the anchors, and `troubleshoot\w*`,
  `diagnos\w*` and `smoke test` join the vocabulary. Deliberately not widened
  further: `\bsteps\b` stays anchored so "Missteps" is not a hit, and
  `test_narrative_headings_still_do_not_count_as_actionable` pins that
  Background / Architecture / Data Flow keep failing — a matcher that accepts
  everything is as useless as one that accepts nothing, and the repo-wide
  assertion looks identical either way.

## [0.18.0] - 2026-07-28

### Added
- **Reader-arc methodology — landscape beginning, what-transfers ending.**
  `skills/educational-writing` gains `references/reader-arc.md`: the post is
  organized around the reader's arc, not the work's chronology. Building and
  tutorial posts open with a conceptual lay-of-the-land sized to the material
  (a paragraph for a small tool, a section for a new domain) and close with a
  what-transfers section — what the reader takes to their *next* project, not a
  summary of this one. The drafting SKILL.md carve-out, session skeleton, and
  review checklist all wire it in, and the contract is CI-pinned
  (`tests/unit/test_reader_arc_contract.py`).
- **Vendored AI-tells catalog + warnings-first lint layer in the educational
  gate.** `references/ai-tells.md` catalogs the tells with machine-readable
  lint data, and `validate_educational.py` grows a lint layer on top of the
  structural gate: AI-vocabulary hits **fail** by default; em-dash density,
  parallelism runs, rule-of-three pileups, cliché conclusions, and a missing
  what-transfers section **warn**. Severities (`fail|warn|off`) and thresholds
  are configurable via the new `quality.lint` config block (`docs/CONFIG.md`).
  Code fences and frontmatter are excluded from scanning. The catalog ships
  into consumer blogs as a `scripts/` sibling mirror of the validator; a blog
  whose `scripts/` predates it prints a loud `LINT SKIPPED` and stays
  gate-only — never a crash, never a silent skip.
- **Blind cold-reader editor pass in `/blog-post` and `/post-rewrite`.**
  `agents/cold-reader.md` — a read-only agent (Read, Grep, Glob) dispatched
  with *no session context* — critiques every draft as a first-time reader
  across five sections (Takeaway mirror, Lost points, Session residue, Arc
  assessment, AI-tell instances), and
  the draft is revised against the critique before the operator ever sees it.
  Both drafting skills carry the dispatch sub-step ahead of the approval
  question (`tests/unit/test_cold_reader_contract.py`).
- **Dotted-key config seeding.** `seed_config.py` now seeds nested keys:
  `quality.lint.enabled` creates the real nested `quality:` block the validator
  reads (boolean value, comment attached, partially-existing blocks extended in
  place) instead of a dead flat string key. Existing values stay byte-for-byte
  untouched, and `/blog-post` Step 0 seeds the flag on first run in a consumer
  blog (`tests/unit/test_seed_config.py`).

## [0.17.0] - 2026-07-27

> **`site_dir` blogs: two files move on your next `/update`.** The CI workflow
> relocates from `<site_dir>/.github/workflows/blog-ci.yml` to
> `.github/workflows/blog-ci.yml`, and the hookify guard from
> `<site_dir>/.hookify.warn-hextra-weight-zero.md` to
> `.claude/hookify.warn-hextra-weight-zero.local.md`. Your edits move with them —
> the stale copy is the `local` side of the merge, so a `MERGE` line on a
> relocated path means your changes are being carried across. The dry-run names
> both sides; read it before applying. **Blogs whose site is the repo root** only
> see the hookify relocation. **After applying, expect gates that never ran to
> start running** — a workflow GitHub was never loading may have a backlog behind
> it.

### Fixed
- **`/update`'s documented invocation always failed (#59).** `python
  tools/update.py --config .blog-craft.yaml --blog .` — the form in the skill —
  raised a bare `CalledProcessError`. `bootstrap-render.sh` runs the Go renderer
  inside ten `( cd "$RENDERER_DIR" && … )` subshells, so a relative `--answers`
  or `--dst` was resolved against `tools/render-template/` rather than the
  caller's directory. Absolute paths worked, which is why it stayed latent: every
  successful run used one. Fixed where the `cd` is — the shell script absolutizes
  both arguments before anything cds, so every caller is fixed at once, including
  a human running the renderer by hand to diagnose it. The audit found four sites
  with this shape, not one: `reproduce.py`'s own `--config` and `--scratch` carry
  the identical break and were unreported. All are resolved at the library
  boundary as well as in argparse.
- **Renderer failures now say why (#59).** `reproduce.py` ran the renderer with
  `check=True, capture_output=True` and never surfaced the streams, so the
  operator got a stdlib traceback pointing at `subprocess.run` while the actual
  cause was one line the renderer had already printed. New `tools/proc.py` keeps
  the capture and attaches it to the exception; `CommandFailed` subclasses
  `CalledProcessError`, so existing handlers are unaffected. All four swallowing
  sites route through it — including `git archive <blog_craft_version>`, whose
  failure is precisely what the "keep `blog_craft_version` accurate" guardrail
  warns about.
- **`.github/**` was materialized under `site_dir`, where GitHub never reads it
  (#61).** For any blog whose Hugo site is not the repo root, the shipped CI file
  landed at `<site_dir>/.github/workflows/blog-ci.yml`. GitHub Actions loads
  workflows from `<repo>/.github/workflows/` and nowhere else, so that file was
  not a workflow — it was an inert YAML document that looked exactly like one.
  No error, no skipped run, no empty check, no entry in the Actions tab.
- **The hookify weight-zero guard had never loaded for *any* blog (#61).** It
  shipped as `.hookify.warn-hextra-weight-zero.md`; hookify globs
  `.claude/hookify.*.local.md` from the project root, so it matched neither the
  directory nor the filename — inert everywhere, not just on `site_dir` blogs.
  It now ships at `.claude/hookify.warn-hextra-weight-zero.local.md`, and its own
  `file_path` pattern carries the site prefix (hookify reports paths from the
  project root, so on a `site_dir` blog the pattern must be
  `<site_dir>/content/…`).
- **A relocated workflow could not have run even in the right place (#61).** The
  template invoked `--config .blog-craft.yaml` and `scripts/…` relative to the
  site root, while the config lives at the repo root. CI's working directory is
  the repository root, which is also the config root, so scripts and content
  globs now carry the site prefix; `--config` and `dossier_dir` do not (both are
  config-root-relative by contract), and the Hugo build gets a
  `working-directory`. A blog with no `site_dir` renders byte-identically —
  pinned by a test against the pre-#61 template across all three deploy kinds.
- **A renamed papers series validates.** `validate_paper` has taken a
  `papers_key` since it was written, but the CLI never passed it — so the series
  check always compared against the literal `"papers"`. On a blog with
  `series: [{key: essays, content_type: papers}]`, `scaffold-paper.sh` writes
  `series: [essays]` into every bundle it creates, and the validator then failed
  each paper on the one field the tool itself had written. The CLI now derives
  the key exactly as the scaffolder does. Caught in review: the first version of
  the papers-glob fix below asserted only the rendered glob *string*, so the test
  passed while the capability it named was false.
- **The CI papers step no longer fails on every non-papers post.** It globbed
  `content/docs/*/*/index.md` and handed the lot to `validate_papers`, which
  validates each file it is given and ERRORS on a post whose `series` lacks the
  papers key — it does not skip. So the step could only pass on a blog whose
  *only* series was papers. It now globs the papers SECTION,
  `content/docs/<key>/`, with the key read from `series[].content_type ==
  "papers"` (default `papers`) — the same derivation `scaffold-paper.sh` uses to
  place a bundle, so a blog that renamed the series is still gated. Selecting by
  path rather than skipping by frontmatter is deliberate: a paper carrying the
  WRONG series still sits in the papers directory, so it is still validated, and
  the series check is exactly what catches it. Latent until now — #61 is what
  makes this file execute for the first time on a `site_dir` blog.
- **The glossary no longer marks abbreviations inside diagram source.**
  `{{< papers/landscape >}}` wraps its `.Inner` in `<pre class="mermaid">` under
  a `quadrantChart` header, but the scanner's exclusions covered the shortcode
  TAG and not its BODY — so `x-axis OSS --> Commercial` read as prose. The
  marker expanded to a `<button popovertarget>` tree inside a chart axis and
  mermaid died with `Lexical error on line 4. Unrecognized text.`. On a real
  blog a full sweep put four of these across four papers, and the only thing
  that objected was a validator running over the RENDERED output, whose error
  names a lexer position and nothing that points back at a glossary sweep.

  The criterion is *the body is renderer source*, not *the shortcode has a
  body*: `papers/pullquote` and `papers/scar` also take `.Inner` and it is
  ordinary prose that must stay markable, so excluding every shortcode body
  would silently drop legitimate markers. Audited across every shipped
  shortcode — `landscape` is the only one that qualifies.

  Two halves, because the applier is idempotent and so never removes what it
  would no longer add: `excluded_spans` stops new markers, and a new
  **placement error** in `validate_glossary` reports the ones an earlier sweep
  already wrote. The key can be perfectly valid and the marker still fatal, so
  existence checks alone cannot catch it.

  Both body detection and the placement report subtract `code_spans`, so a post
  that *documents* the shortcode inside a fence is not failed by its own example
  — the invariant `markers_in` already honoured, and the one thing that must not
  drift between the two marker views. The opening tag and the body are each
  tempered against their own delimiters: without that, backtracking lets an
  opener quoted in inline code reach the NEXT block's `>}}` and report that
  block's body as its own, un-marking every paragraph in between — an
  over-broad exclusion is the failure this feature must not have. The `{{% %}}`
  form is covered too.

### Added
- **A declared path-ROOT model (#61).** `templates/manifest.yaml` gains a
  `roots:` section answering, per path, *who defines this path's location — the
  Hugo site, or a tool that reads it from the repository root?* The distinction
  is not "is it a dotfile": `.gitignore` is site-rooted (nested gitignores govern
  their own subtree), `.github/**` and `.claude/**` are not.
  `tests/unit/test_path_roots.py` requires exactly one root per materialized path
  across every `--src` root `bootstrap-render.sh` renders, so a new template file
  cannot merge without a reviewer answering the question. An undeclared path
  falls back to `site` at runtime — the pre-#61 behaviour — so a missed
  declaration is a failing test, never a broken blog.
- **`/update` relocates instead of re-adding dead files (#61).**
  `templates/manifest.yaml`'s `legacy_dests:` records where earlier releases put
  a path that has since moved; one table covers both migration axes (a root
  change *and* a rename). Without it, `plan_update` reads an absent managed path
  as `add` and re-creates the dead file on every run. New plan actions:
  `RELOCATE` (a move) and `PRUNE` (a stale duplicate under an already-correct
  destination). A conflict writes nothing and removes nothing — both copies stay
  and both are named, keeping the never-auto-resolve contract intact through a
  relocation.
## [0.16.2] - 2026-07-27

### Documentation
- **The backfill warning is documented where operators meet it (#60).** 0.16.1
  shipped the check that names the `merged` paths a fallback base may have
  frozen, but only the CHANGELOG described it — an operator-facing warning with
  no entry in the skill or the config contract. `skills/update/SKILL.md` now
  explains what the backfilling run is telling you and how to act on it (diff
  each named path against a fresh render; a difference is shipped content an
  earlier run dropped), and `docs/CONFIG.md` §11 carries the short form. The
  archived spec gains a "Shipped beyond this spec" section recording the design
  it did not anticipate: the spec treats the fallback purely as a forward
  compatibility path, and misses that recording the first snapshot also freezes
  whatever the tree already holds.
- **Acceptance row UB-5** books the behaviour, which shipped with tests but no
  matrix row — the backfill the repo's acceptance rule owes on any PR that ships
  a capability.
- Plan and spec for #60 archived to `docs/superpowers/implemented/`; the UB-1…5
  origin refs follow them.

## [0.16.1] - 2026-07-27

### Fixed
- **Enabling a `features.*` flag no longer silently drops its contribution to
  merged files (#60).** `/update` recovered the 3-way base by re-rendering the
  templates at the recorded `blog_craft_version` — but fed them the config the
  operator had *just* edited. The base therefore already contained the new
  feature while the on-disk file did not, so `diff3` read the file as a
  deliberate deletion and kept the deletion. Enabling `features.glossary` on a
  synced blog added `abbr.html`, `glossary-index.html` and `glossary.css` but
  never the `Validate glossary` CI step, under a printed `MERGE` and an `update
  applied` — five of six planned paths landing is what made it read as success.
  Not glossary-specific: a changed `site_dir`, palette or series list had the
  identical shape, and every `merged` path was exposed — `hugo.toml`,
  `assets/css/**`, `.github/**`, `README.md`. The base is now
  `render(config_at_last_sync, templates_at_recorded_version)` in both halves,
  the first coming from a new sync snapshot. Documented as `docs/CONFIG.md` §11.

### Added
- **`.blog-craft.sync.yaml` — the sync snapshot.** The config, verbatim, as of
  the last successful sync; written by `bootstrap-render.sh` and by every
  conflict-free, unscoped `update.py --apply`, and classified `content` so the
  update flow never touches it. One small YAML file, not a rendered baseline tree
  (spec §8.2). Blogs synced before it existed keep working: `/update` warns that
  its base is approximate and backfills the snapshot, so the run after that is
  exact. **Commit the file** — an untracked snapshot is lost on the next clone.
- **`NOOP` as a distinct update outcome.** A 3-way merge that resolves entirely
  in the blog's favour writes nothing; reported as `MERGE` it was
  indistinguishable from one that shipped something, which is what kept #60
  invisible for a release. A `NOOP` on a path you expected to change is now the
  visible fingerprint of a wrong base. The dry-run also prints a per-action
  tally.
- **The backfilling run names what it may have frozen.** Recording the first
  snapshot fixes every future update, but it also baselines whatever the tree
  currently holds — including a change an earlier, pre-#60 run already dropped.
  From the run after that, such a path is an ordinary `NOOP` with no warning on
  it: the snapshot asserts "synced to this config" over a tree that does not
  match, and the tool stops disagreeing. So the one run that can still tell you
  now does, listing by mapped destination every `merged` path its fallback base
  resolved to `NOOP`, with how to diff them against a fresh render. Silent on a
  snapshot-backed run, and silent when the fallback decided nothing — a warning
  that fires on clean plans is one operators learn to skip.

## [0.16.0] - 2026-07-27

### Added
- **`features.mermaid_csp_init` — mermaid survives a strict CSP (#58).** The
  third instance of the failure class 0.15.0 fixed twice, and the one that got
  away: the Hextra theme initialises mermaid from an inline `<script>`, which
  `script-src 'self'` drops. `mermaid.js` self-starts, so diagrams still
  *appear* — always in the light theme, no longer following the dark/light
  toggle, with no build error and nothing in the console. Enabling the feature
  materializes `assets/js/mermaid-init.js`, which re-implements the theme's two
  behaviours (source capture + `MutationObserver` re-render) from an external
  asset; the theme's block stays in the markup, inert.

  **Opt-in, unlike the 0.15.0 fixes, and the asymmetry is the point.** Those
  replaced inline scripts blog-craft *itself* emitted, so nothing was left to
  collide with. This one supersedes a script inside the **pinned theme**, which
  blog-craft cannot remove — on a site with no CSP that block still runs, and
  shipping ours unconditionally would give every such site two
  `mermaid.initialize()` calls and two MutationObservers racing the same nodes.
  The flag therefore tracks a fact about the deployment, not a preference.
  Documented as `docs/CONFIG.md` §10.

- **`tests/unit/test_mermaid_csp_init.py`** — the guard, and the reason this bug
  outlived #56. `test_templates_csp_safe.py` asserts a *built* page carries no
  inline `<script>`, but its fixture post contains no diagram, so the theme never
  loads its mermaid partial and that assertion passed **vacuously** against this
  failure. The new guard builds a page that actually uses mermaid and pins both
  directions (flag on ⇒ external, deferred, same-origin `mermaid-init` in the
  output; flag off ⇒ asset never materialized, nothing referenced). It also
  asserts the theme *still* emits the inline init being superseded — keyed on
  `dataset.original`, a load-bearing substring rather than a cosmetic one — so a
  theme bump that fixes this upstream fails loudly and says to retire the flag,
  instead of silently leaving two initialisers behind. Deliberately does **not**
  assert "no inline script" on a mermaid page: there is one, blog-craft does not
  own it, and the guarantee that matters is that a working external superseder
  ships alongside it.

## [0.15.0] - 2026-07-26

### Fixed
- **Two templates emitted an inline `<script>`, which a CSP silently drops
  (#56).** `script-src 'self'` without `'unsafe-inline'` is the ordinary
  hardening posture for a public blog, and it drops inline blocks with no build
  error and nothing in the console an author would think to look for — the
  feature simply renders and does nothing. The read-tracker's "Clear read
  history" link cleared nothing, and `{{< asciinema >}}` never started a player.
  Both now behave through external assets, with per-instance configuration
  travelling as `data-*` attributes. The read-tracker feature already shipped its
  main logic as an external asset, so these were the two call sites that missed
  an established pattern — structurally the same as `resize` vs
  `crop_resize`/`ico` in #53.

### Added
- **`assets/js/asciinema-init.js`** — reads the shortcode's `data-*` attributes
  and bootstraps the player. Loaded (deferred, after the player library) only on
  pages that use the shortcode, matching how `read-tracker.js` is wired.
- **`.clear-read-history` in `custom.css`** — replaces the inline `style`
  attribute on the footer link, so that partial emits no inline markup at all.
- **`tests/unit/test_templates_csp_safe.py`** — the guard. Fails on any inline
  `<script>` in an HTML-emitting template, ignoring prose inside Go-template and
  HTML comments (a note explaining why a handler moved out of a `<script>` is not
  an offence — this fired on its own first draft) and skipping `.js.tmpl` /
  `.css.tmpl`, which are not markup. Carries a detector self-test pinning both
  match directions so the guard cannot go vacuous, plus a Hugo build asserting
  the wiring survives in the OUTPUT — external scripts loaded, `data-*` present,
  zero inline blocks. Inline `style=` is deliberately out of scope: `abbr.html`
  needs a unique `anchor-name` per trigger and `screenshot.html` a per-invocation
  `max-width`, and `style-src` is commonly left permissive where `script-src` is
  not.

- **asciinema-player is vendored and served same-origin (#56).** `head-end.html`
  loaded both the player script and its stylesheet from `unpkg.com`, which was
  wrong three ways at once: a `script-src 'self'` CSP blocks it outright (so
  fixing the inline `<script>` above would have left the feature broken anyway),
  the tags carried no Subresource Integrity so a substituted CDN response would
  have executed unchecked, and a CDN outage took the feature down with it.
  Serving from the blog's own origin resolves all three — which is why there is
  still no `integrity=` attribute: pinning a hash to a URL the CSP rejects would
  have been motion without progress. Apache-2.0, with `LICENSE` and a
  `PROVENANCE.md` recording version, sha256s and the update procedure. Hugo
  publishes an `assets/` resource only when a template retrieves it and both are
  gated behind `.HasShortcode "asciinema"`, so a blog that never uses the
  shortcode carries the files in its repo and ships **zero bytes** of them to
  readers. New `assets/vendor/**` manifest rule (framework) — deliberately not
  under `assets/css/**`, which is `merged`, because 3-way-merging a minified
  upstream bundle is meaningless.
- **`0.14.1` had no CHANGELOG entry** — added retroactively above, and
  `tests/unit/test_changelog.py` now makes the omission impossible: the version
  in `pyproject.toml` must have a matching section, released sections must be
  ordered newest-first, and `[Unreleased]` must survive. Two gates already gate
  the version (`bump_version.py --check`, `check_version_bump_needed.py`) and
  nothing gated the record of what changed.

## [0.14.1] - 2026-07-26

### Fixed
- **`srcset` could make the full-resolution image unreachable (#55).**
  `opt-image.html` built its candidate list from `slice 480 960 $maxW` and then
  clamped each candidate with `le $w $srcW` — comparing the cap against itself
  rather than against the primary actually emitted. Whenever the source was
  **narrower than the cap**, that top candidate failed the clamp and was dropped,
  leaving nothing in the srcset matching the primary. That is not a missing size:
  per the HTML spec, once a `srcset` carries `w` descriptors the `src` attribute
  stops being a selection candidate, so the full-resolution derivative
  `opt-image` had just generated became **unreachable** and the browser upscaled
  the largest survivor. With no `sizes` attribute it also assumes `100vw`, which
  makes the upscale deterministic rather than occasional, and every derivative
  still returns 200 so nothing fails server-side. Measured downstream on frank
  (derio-net/frank#710): banners at 2169w under a 2560 cap and covers at 1424w
  under a 1600 cap both emitted `480w, 960w` only — 179 affected images, a 2.0×
  upscale on a DPR-2 viewport. The top candidate now comes from `$primary.Width`
  and reuses the primary resource rather than re-`Resize`-ing to its own width
  (which would emit a byte-identical second file under a different hash). The
  existing tests all fed a source *larger* than the cap, where the cap and the
  primary width coincide and the defect cannot appear.

  *(Entry added retroactively in #57 — 0.14.1 shipped without one. Nothing
  enforced a CHANGELOG section at the time; `tests/unit/test_changelog.py` now
  does.)*

## [0.14.0] - 2026-07-26

### Fixed
- **Post covers went out unoptimized (#53).** `docs/single.html` rendered the
  cover as a raw `<img>` while every other image path — `list.html` (the cover
  *thumbnail*), `render-image.html`, `screenshot.html`, `site-banner.html` —
  went through `opt-image.html`. So the largest image on the page was the one
  image skipping WebP conversion, `maxWidth` capping and `srcset`: a retina
  display got no high-DPI variant and a phone downloaded the full-size asset.
  The partial and `[params.imageOptimize]` were both already shipped and
  enabled; only this call site was missed. `test_image_optimize.py` never caught
  it because its fixture leaves the papers content-type off, so the layout
  carrying the cover was never materialized in the test blog — the test now
  enables it, drops a `cover.png`, and asserts the cover is capped WebP with a
  srcset.
- **`.reference-pool/README.md` documented the v4 chain v5 removed (#53).** It
  described reference selection as a three-tier precedence chain that "stacks",
  which `docs/CONFIG.md` has said does not run for a v5 entry since 0.10.0. A
  blog bootstrapped today got a README contradicting its own engine. Rewritten
  to the v5 contract (exactly one `primary`, `clothing:` anchors, order is
  load-bearing), with the v4 chain kept as an explicit legacy note.

### Added
- **`resize` accepts `target` and `size` (#53).** Of `post_process()`'s three
  steps, `crop_resize` and `ico` already wrote to a `target` and `ico` already
  took `size` as a square shorthand — `resize` alone always clobbered the source
  image. That made a one-master-to-many-derivatives pass inexpressible, because
  each `resize` destroyed the source the next step had to read; the canonical
  favicon set (crop square, then fan out to apple-touch/32/16/ico) could not be
  written. `resize` now honours both, strictly backwards compatibly: with
  `width`/`height` and no `target`, behaviour is unchanged. `post_process()` had
  no test coverage at all, which is how the three steps drifted apart —
  `tests/unit/test_post_process_steps.py` now pins the shared contract.

## [0.13.1] - 2026-07-26

### Fixed
- **The glossary definition panel opens next to the term it defines (#49).** It
  was opening in the top-left corner of the viewport — 375px left and 299px above
  the abbreviation, on top of the page `<h1>`. The Popover API's top layer decides
  stacking, not coordinates, so a panel nobody positions takes the UA default and
  lands in the corner; `glossary.css` styled the panel but never placed it. The
  `{{< abbr >}}` shortcode now emits a unique `anchor-name` per trigger, derived
  from the panel id it already computes, with a matching `position-anchor` on the
  panel, and `glossary.css` anchors the panel below the term — flipping above it
  at the viewport foot and flipping its inline side at the edge. Browsers without
  CSS anchor positioning get a bottom-centred, viewport-clamped dock rather than
  the corner. Every unit test passed while the bug was live, because they assert
  structure and never position; `tests/unit/test_glossary_css.py` now pins the
  placement contract, and matrix row GL-9 books the part only a browser can check.

## [0.13.0] - 2026-07-26

### Added
- **Abbreviation glossary (`features.glossary`, opt-in).** A teaching blog leans
  on acronyms; the reader who does not know one has to leave the page. This
  feature lets them click instead. A blog-wide `data/glossary.yaml` registry
  holds `{name, description, url?}` per term; `{{< abbr "NUT" >}}` renders a
  click-to-open definition panel and `{{< glossary-index >}}` renders the whole
  registry alphabetically. **Zero JavaScript** — the trigger is a
  `<button popovertarget>` and the panel a `<span popover>`, so click/tap, Esc,
  click-away, keyboard focus and top-layer stacking are native browser
  behaviour. An optional second positional argument overrides the displayed text
  (`{{< abbr "SLO" "SLOs" >}}`) so plurals never fork a registry entry. No config
  schema bump — `features` passes through untouched, so an existing v5 blog opts
  in with two lines and an `/update`. See `docs/CONFIG.md` §9.
- **`/glossary` skill.** Scans one post, one series, or a whole blog, proposes a
  definition per abbreviation grounded in the sentence it was found in, shows the
  registry diff before writing, and marks the first occurrence of each term.
  Idempotent — a second sweep over an already-marked series changes nothing.
  Mirrored to OpenCode as `blog-craft-glossary`.
- **`tools/validate_glossary.py`** — the CI gate. Errors on a marker with no
  registry entry, an entry missing `name`/`description`, a relative `url`, or two
  keys differing only in case; warns on unused entries and an unsorted registry.
  Markers inside code fences are ignored, so a post documenting the shortcode is
  not gated on its own example. Ships at `scripts/` with its `glossary_scan.py`
  companion for plugin-free CI.

### Fixed
- **`test_explainers_hugo.py` was a time-of-day flake.** `scaffold-explainer.sh`
  stamps `date:` from the *local* date, but Hugo reads a bare date as midnight in
  the *site* timezone — so between local midnight and UTC midnight a freshly
  scaffolded post is future-dated and Hugo silently omits it while still exiting
  0. The test now stamps a post a day ahead (making the failure deterministic
  rather than clock-dependent) and passes `--buildFuture`.

## [0.10.0] - 2026-07-20

### Added
- **Config schema v5: composable composition (operator-directed refactor).**
  `image.composition_orders` is a NAMED map of orders (`hero`, `scenery`, ...);
  entries pick one via `composition.order` (a `composition_orders[name]`
  reference or an inline token list; absent -> `hero`). Order tokens gain the
  bracket form `layer[chunk]` (e.g. `reference_guidance[anchor]`), resolving a
  dict layer's named chunk directly. Entries move to a `composition:` block —
  `scene` (was `prompt`), `modifiers` (the selector fields; a value like
  `papers[white_lab_coat]` descends a nested table directly), and
  `reference_images` (`{primary, clothing: [...]}`), which is EXPLICIT: for v5
  entries the v4 precedence chain (config `reference_image` -> pool) never
  runs — what is declared is sent. Legacy v4 entries and configs keep working;
  one engine serves both. New `migrations/004_to_005.py` (config) and
  `tools/migrate_prompts.py` (entries, freezing the old precedence chain's
  pick into explicit `primary`). The scaffolder emits v5 entries.


## [0.9.0] - 2026-07-20

### Added
- **Generic `_select` layer walk (config schema v4).** The composition engine's
  last two hardcoded layer names — `torso` (series + variant index) and `mood`
  (named preset with free-form passthrough) — become config data: any map
  layer resolves through a declared `_select` walk (default: the layer's own
  name selects; free-form passthrough at the last step; intermediate misses
  skip). frank's rule ships as `_select: [[torso, series], torso_variant]`,
  written by `migrations/003_to_004.py`, and the parity fixtures' expected
  strings are untouched — byte-identical composed prompts, engine vocabulary
  zero (#39 / spec D1).
- **`site_dir` config key.** A blog may keep `.blog-craft.yaml` at the repo
  root with the Hugo site in a subdirectory (frank: `blog/`). `/blog-post`
  scaffolding and `/update` both honour it (#39 item 4).
- **`/update` path mapping + `--only` scoping.** Update destinations follow
  the blog's config (`site_dir`, `image.reference_pool`,
  `image.prompts_file`); `--only '<glob>'` scopes a run — migrating just the
  image machinery into an existing blog is now one command. Adoption of
  never-bootstrapped blogs documented in the update skill (spec D6).
- **Config-declared character sheets.** `gen-character-sheet.py` reads
  `image.character_sheet.layers` (default `[persona, visual_constants]`,
  byte-identical output; a frank-style blog sets `[base_character]`) instead
  of hardcoding layer names (spec D8).
- **`validate_images.py` image-entry gate.** Duplicate keys, missing fields,
  dead `references:` paths, escaping outputs, and selector walks that silently
  resolve to nothing now fail blog CI (unconditional step, mermaid-gate
  style). Replaces frank's orphaned image-pipeline suite (spec D8).
- **`extract-subject.swift`** (Apple Vision subject isolation, macOS-only)
  ships as a framework script for building `.reference-pool/*/subjects/`
  renders; workflow documented in the pool README.
- **`blog_config.py`** — dotted-path config reader for shell tooling, mirrored
  into blogs like the validators.

### Fixed
- **`blog-post-create.sh` ignored every documented `image.*` key (#39).** It
  now reads `site_dir`, `image.prompts_file`, `image.output_dir` from the
  config it already required; the appended entry is **scene-only** with
  selector fields (`--entry-field k=v`, ints stay ints) so the engine composes
  layers around it instead of double-composing; `--output` overrides the cover
  path; `--no-generate` creates bundle + entry without an API call so
  `--print-prompt` can preview first; and the hard requirement on
  `static/images/reference.png` (`exit 3`) is gone — the generator's own
  reference precedence decides.
- **An image entry's `references:` anchors never reached the model (#39
  item 5).** Absorbed from PR #40 (`entry_reference_paths()`, payload-order
  `--dry-run` listing, ordering + signature guards) — and fixed the second
  `_gen_bytes` caller PR #40 missed: `gen-character-sheet.py` now passes
  `root`, with an ast+inspect guard so the call sites can't drift again.
  Supersedes PR #40.
- **Skills spoke a dead vocabulary (#39 item 3).** `blog-post` Step 6
  hand-composed prompts from `metaphor.*` keys the shipped config never had
  (double-composing on layered blogs) and Step 7 read `image_gen.api_key_env`;
  `bootstrap-blog` collected `metaphor.*`/`image_gen.*` and wrote
  `metaphor.reference_image` while the generator reads
  `image.reference_image`. All skills now speak the shipped `image.*`
  contract, and `--print-prompt` is the single source of composed prompts.

## [0.8.0] - 2026-07-17

### Fixed
- **OpenCode mirror + uv.lock sync drift:** `scripts/install.sh` no longer
  leaves the working tree dirty on every run. The committed `.opencode/` skill
  mirrors were stale (broadsheet #22 and archetype-modes #35 never re-synced);
  they are now regenerated to match canonical `skills/`, and
  `tests/unit/test_opencode_sync.py` fails CI on any future mirror drift.
  `uv.lock` pinned the project at 0.4.0 while `pyproject.toml` had moved on
  (bumps never touched the lockfile); `tools/bump_version.py` now keeps
  `uv.lock`'s blog-craft `version` in lockstep (name-anchored — the line-1
  `version = 1` schema is never touched) and `--check` (the committed-repo
  self-consistency tripwire) now covers it.

## [0.7.0] - 2026-07-17

### Added
- **Explainer archetype modes:** `scaffold-explainer.sh --archetype <id>` now
  scaffolds all six explainer modes (`feature-deep-dive`, `skill-presentation`,
  `skill-comparison`, `testing-pyramid`, `deployment-strategy`,
  `security-posture`), each emitting that mode's section structure — previously
  five were guidance-only prose with no scaffold. `validate_explainers.py`
  gained a structural check: a post's `##` sections must match its declared
  archetype's recipe (every heading, in order; extra sections allowed), and an
  unknown archetype is rejected. Both scripts mirror into
  `templates/content-type-explainers/shared/scripts/`; docs updated in
  `skills/explainers/SKILL.md` and `references/archetypes.md`.

## [0.6.0] - 2026-07-16

### Added
- **Batch-rewrite changelog (#28):** `tools/assemble_changelog.py` assembles a
  per-post campaign changelog from per-post change entries — hoisting the items
  common to every post into a "Conventions Applied to Every Post" table
  (set-intersection, no manual dedup) and rendering the frank format. Documented
  in `skills/educational-writing/references/changelog.md` and wired as the
  end-of-campaign step in `post-rewrite`'s batch mode.

## [0.5.0] - 2026-07-16

The first release under controlled versioning — it also establishes the scheme
itself and folds in four features that had merged without a version bump.

### Added
- **Controlled versioning (#18):** `pyproject.toml` is the single canonical
  version; `tools/bump_version.py` syncs both `.claude-plugin` manifests;
  `tools/check_version_bump_needed.py` fails a PR that changes the shipped
  surface (`templates/`, `tools/`, `skills/`, `agents/`, `.claude-plugin/`)
  without a bump; `.github/workflows/auto-tag.yml` cuts `vX.Y.Z` + a Release on
  merge. Bootstrapped blogs now stamp a resolvable `blog_craft_version` tag.
- **Diagram quality gate (#25):** how-to / tutorial posts must carry a
  `mermaid` diagram (`gate.require_diagram`, on by default; `diagram_exempt`
  opt-out).
- **Batch / campaign post-rewrite mode (#26):** a documented small-batch,
  in-place, live-preview workflow plus the reproducible `scripts/batch-gate.sh`.
- **Broadsheet explainer style (#22):** a warm-dark editorial `--style`,
  `--embed-fonts` self-contained web-font embedding, per-style Mermaid theming,
  and `references/schematics.md`.
- **Build-time Mermaid syntax validator (#27):** `tools/validate_mermaid.py`
  lints `mermaid` fences (subgraph-targeting edges, bare `<br>`, unbalanced
  brackets) across all content types; on by default, opt out with
  `quality.mermaid_syntax: false`.

### Fixed
- Registered the `validate_educational.py` and (now) `validate_mermaid.py`
  tool↔template mirror pairs in the byte-identity guard (#25/#27).

[Unreleased]: https://github.com/derio-net/blog-craft/compare/v0.6.0...HEAD
[0.6.0]: https://github.com/derio-net/blog-craft/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/derio-net/blog-craft/releases/tag/v0.5.0
