<!-- fr:journal-schema=6 -->
# Journal: 2026-07-image-composition-system

<!-- fr:journal kind=discovery scope=spec id=carry-img-comp-31516a7ae5d0 created=2026-12-20T19:35:00+00:00 -->
### carry-img-comp-31516a7ae5d0 · discovery · Historical image-composition results recorded after #43

The former docs/acceptance/matrix.yaml on chore/archive-image-composition-plan recorded these one-off results on 2026-07-20 after #43 merged. They were marked skipped, not automated. This is a recovery of that evidence, not a new walk or a change to the folded matrix.

07d79f133a8a: IMG-COMP-8 (Test Plan A, frank#666) reported 84 byte-identical prompts, identical --dry-run payload and successful validate_images. IMG-COMP-9 (Test Plan B, gondor-blog#7) reported 16 byte-identical prompts and an end-to-end /blog-post scaffold in test mode.

31516a7ae5d079a8b17457792744415491e6e6fd: IMG-COMP-10 (stoa-blog#8) reported decomposition of double-composed prompts into base_style/world_rules/cast/location layers without an engine change; validate_images passed on 11 entries. The old matrix cited each project’s .blog-craft.yaml. These reports do not certify current behavior.
