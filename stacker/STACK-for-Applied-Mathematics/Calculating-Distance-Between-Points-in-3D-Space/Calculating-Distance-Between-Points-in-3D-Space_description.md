GOAL: Compute the exact distance between two points in three-dimensional space.
DESCRIPTION: Two points P and Q are given as row vectors of small non-negative integers; the student enters the distance |PQ| in exact form (a hint says to type the square root as sqrt(x)), for example sqrt(29).
STRUCTURE: One part, one box, one tree `prt1`.
RANDOMIZATION: P's coordinates come from rand(matrix([5,2,9])): 0 to 4, 0 to 1, 0 to 8; Q's from rand(matrix([4,3,3])): 0 to 3, 0 to 2, 0 to 2. Nothing stops P from equalling Q (about 1 variant in 135), which gives distance 0.
ANSWER TESTS: `d` = sqrt(R.R) with R = P − Q, under algebraic equivalence; the box is a numerical input with decimals refused, so the exact surd is needed.
FEEDBACK: A full mark for the right distance. An answer equal to d², the square root forgotten, gets 0 with a note saying so. Penalty 0.1. The worked solution forms R = P − Q, writes the root of the sum of squares of its entries and gives d.
KEYWORDS: vector between two points; distance formula in R^3; surds, distance, 3D space, distance formula, points, vectors, exact form, square root

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
