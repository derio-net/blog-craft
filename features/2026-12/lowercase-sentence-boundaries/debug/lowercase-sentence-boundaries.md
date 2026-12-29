<!-- fr:journal-schema=7 -->
# Journal: 2026-12-lowercase-sentence-boundaries--lowercase-sentence-boundaries

<!-- fr:journal kind=repro scope=debug id=lowercase created=2026-12-29T17:13:54+00:00 -->
### lowercase · repro · Two short sentences read as one long sentence

The published Herdr guide used a full stop and a space before fr. The checker counted both sentences together and rejected a paragraph that met the individual limit.

<!-- fr:journal kind=root-cause scope=debug id=boundary created=2026-12-29T17:13:57+00:00 -->
### boundary · root-cause · The sentence boundary lookahead admits uppercase but not lowercase letters

The splitter already skips known abbreviations. Accept lowercase starts after terminal punctuation too, without splitting inside code or words.

<!-- fr:journal kind=finding scope=debug id=lower-start created=2026-12-29T17:16:41+00:00 state=fixed -->
### lower-start · finding [fixed] · Recognize lowercase names after sentence punctuation

The checker and its template now accept lowercase starts and retain the abbreviation guard. 310 checker, template, version and changelog tests passed.

<!-- fr:journal kind=review scope=debug id=debug-review created=2026-12-29T17:25:35+00:00 -->
### debug-review · review · Independent checker review

SplitterReview raised d-r1: a quoted abbreviation before a lowercase continuation needs the same exception as a bare one.

<!-- fr:journal kind=finding scope=debug id=d-r1 created=2026-12-29T17:25:35+00:00 state=open review_scope=in -->
### d-r1 · finding [open] (reviewer: in scope) · Preserve quoted known abbreviations

The abbreviation guard retained an opening single quote and split before the lowercase continuation.

<!-- fr:journal kind=finding scope=debug id=d-r2 created=2026-12-29T17:25:35+00:00 state=open review_scope=in -->
### d-r2 · finding [open] (reviewer: in scope) · Check guide coverage exceptions

PinnedReview reported a universal writing-check claim in the downstream super-fr docs/docs-currency.md.

<!-- fr:journal kind=finding scope=debug id=d-r2-resolved created=2026-12-29T17:25:35+00:00 state=refuted resolves=d-r2 -->
### d-r2-resolved · finding [refuted] · resolves d-r2: Check guide coverage exceptions

Not a defect of this patch. The session attributed the downstream review to both runs. The named guide exists only in super-fr, where the claim was corrected in ace4d492b3.

<!-- fr:journal kind=finding scope=debug id=d-r1-resolved created=2026-12-29T17:25:35+00:00 state=fixed resolves=d-r1 -->
### d-r1-resolved · finding [fixed] · resolves d-r1: Preserve quoted known abbreviations

QuotedCheck confirmed both checker copies now recognize single-quoted and bracketed abbreviations. 313 tests passed.
