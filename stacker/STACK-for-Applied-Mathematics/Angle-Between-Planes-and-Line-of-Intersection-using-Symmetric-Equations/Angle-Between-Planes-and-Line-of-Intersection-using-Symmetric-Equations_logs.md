# Metadata — top/STACK-for-Applied-Mathematics/Angle-Between-Planes-and-Line-of-Intersection-using-Symmetric-Equations.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Applied Mathematics", a Moodle XML export of 2026-11-27.
- **Title:** Angle Between Planes and Line of Intersection using Symmetric Equations
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** 3 of the 80 deployed variants removed (seeds 1195211190, 118259476, 871888000)
- **Why:** on those the question variables fail (`quotient' by `zero'), so a student given one gets a broken question; the other 77 run
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: passes, with warnings.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 2 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
