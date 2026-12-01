# Metadata — top/STACK-for-Applied-Mathematics/Tangent-Unit-Vector-at-a-Given-Point-on-a-Curve.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Applied Mathematics", a Moodle XML export of 2026-11-27.
- **Title:** Tangent Unit Vector at a Given Point on a Curve
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the point drawn as `tt:rand_with_step(1,5,1)` instead of from 0 (the other draws unchanged)
- **Why:** at t = 0 the curve's z = c t log(t) is undefined, so one variant in six had no model answer and no tree ran
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
