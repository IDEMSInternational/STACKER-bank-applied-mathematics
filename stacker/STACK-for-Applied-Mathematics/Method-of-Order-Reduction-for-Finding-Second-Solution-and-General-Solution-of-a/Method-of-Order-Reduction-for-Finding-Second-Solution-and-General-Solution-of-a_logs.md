# Metadata — top/STACK-for-Applied-Mathematics/Method-of-Order-Reduction-for-Finding-Second-Solution-and-General-Solution-of-a.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Applied Mathematics", a Moodle XML export of 2026-11-27.
- **Title:** Method of Order Reduction for Finding Second Solution and General Solution of a Second-Order Differential Equation
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — tree roots listed first (STACKER issue #74)

- **Changed:** in prt3, the root (the node no other node points to) is now listed first; nothing else moved.
- **Why:** Moodle reads a tree's root from its links, the STACK-API from the order, so on the STACK-API (STACKER, PreTeXt books) this tree started at the wrong node. Unchanged in Moodle.

## Entry 3 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** 3 of the 108 deployed variants removed (seeds 693944080, 648802792, 893071086)
- **Why:** on those the question variables fail (Division by zero), so a student given one gets a broken question; the other 105 run
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: grading problems.
