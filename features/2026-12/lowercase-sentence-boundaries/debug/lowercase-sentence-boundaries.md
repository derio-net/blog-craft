<!-- fr:journal-schema=7 -->
# Journal: 2026-12-lowercase-sentence-boundaries--lowercase-sentence-boundaries

<!-- fr:journal kind=repro scope=debug id=lowercase created=2026-12-29T17:13:54+00:00 -->
### lowercase · repro · Two short sentences read as one long sentence

The published Herdr guide used a full stop and a space before fr. The checker counted both sentences together and rejected a paragraph that met the individual limit.

<!-- fr:journal kind=root-cause scope=debug id=boundary created=2026-12-29T17:13:57+00:00 -->
### boundary · root-cause · The sentence boundary lookahead admits uppercase but not lowercase letters

The splitter already skips known abbreviations. Accept lowercase starts after terminal punctuation too, without splitting inside code or words.
