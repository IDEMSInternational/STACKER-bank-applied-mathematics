GOAL: Express a Cartesian point with coordinates 0 or ±1 in polar form (r, θ).
DESCRIPTION: A point (x, y) with x = ±1 and y in {−1, 0, 1} is given; the student enters r and θ in two boxes.
STRUCTURE: Two boxes, but only r is marked: the tree `prt1` tests `ans1` alone, and `ans2` (θ) is in no tree.
RANDOMIZATION: `xa` is −1 or 1; `ya` is 0, −1 or 1.
ANSWER TESTS: r: `ta_1` = sqrt(x² + y²), any equivalent form. θ: not marked. Its model answer `ta_2` is |atan(y/x)|, which is right only for (1, 0) and (1, 1). For (−1, 0) it gives 0 instead of π; for (1, −1) it gives π/4 instead of −π/4 or 7π/4; for (−1, ±1) it gives π/4 instead of 3π/4 or 5π/4.
FEEDBACK: Right or wrong for r only, penalty 0.1. The worked solution recalls tan θ = y/x and r² = x² + y², then says "in the first quadrant" θ = `ta_2` whatever the point's quadrant.
KEYWORDS: polar coordinates, r from x and y, tangent of the angle, arctangent, polar coordinates, rectangular coordinates, Cartesian to polar, radius, angle, arctangent, conversion

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
