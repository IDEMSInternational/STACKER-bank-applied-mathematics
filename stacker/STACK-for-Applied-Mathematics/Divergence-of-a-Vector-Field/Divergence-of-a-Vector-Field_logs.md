# Metadata — top/STACK-for-Applied-Mathematics/Divergence-of-a-Vector-Field.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Applied Mathematics", a Moodle XML export of 2026-11-27.
- **Title:** Divergence of a Vector Field
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the worked solution's `\(\displaystyle \mathbf{F}=... \mathbf{k}\]` closed with `\)`
- **Why:** opened as inline maths and closed as display maths, so the rest of the solution rendered wrong
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: fails STACK's checks.

## Entry 3 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the second example's `\[\text{div}(\mathbf{F}) = ... ={@aa@}\)` closed with `\]`
- **Why:** opened as display maths and closed as inline maths (the second crossed pair in this worked solution)
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: passes, with warnings.

## Entry 4 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
