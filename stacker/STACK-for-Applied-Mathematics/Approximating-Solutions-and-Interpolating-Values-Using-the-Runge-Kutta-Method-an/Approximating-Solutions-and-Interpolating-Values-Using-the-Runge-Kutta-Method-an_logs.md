# Metadata — top/STACK-for-Applied-Mathematics/Approximating-Solutions-and-Interpolating-Values-Using-the-Runge-Kutta-Method-an.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Applied Mathematics", a Moodle XML export of 2026-11-27.
- **Title:** Approximating Solutions and Interpolating Values Using the Runge-Kutta Method and Linear Interpolation
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** 1 of the 100 deployed variants removed (seeds 566601451)
- **Why:** on those the question variables fail (inpart: invalid index 3 of list or matrix), so a student given one gets a broken question; the other 99 run
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 2 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
