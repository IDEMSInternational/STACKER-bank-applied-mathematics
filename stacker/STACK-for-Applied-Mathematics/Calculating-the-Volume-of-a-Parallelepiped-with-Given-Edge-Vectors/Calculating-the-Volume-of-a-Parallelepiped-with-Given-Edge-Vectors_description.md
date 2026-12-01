GOAL: Find a parallelepiped's volume from three edge vectors, as the absolute value of the scalar triple product.
DESCRIPTION: Vectors a, b, c with small non-zero integer components are given as the coterminous edges; the student enters the volume, a non-negative integer, in cubic units.
STRUCTURE: One part, one box, one tree `prt1`.
RANDOMIZATION: a's components come from −5..5, −6..5, −4..7, not 0. b's from −5..5, −4..5, −9..9, not 0 and different from a's matching component. c's from −8..5 and −5..5 with the same kind of exclusions, and c_z from −6..7, also excluding b_z c_y/b_y and b_z c_x/b_x.
ANSWER TESTS: `ta` = |a · (b × c)|, any equivalent form; decimals refused.
FEEDBACK: The negative of the volume (the triple product with the absolute value forgotten, when it is negative) gets 0.5, with "Volumes cannot be negative." Penalty 0.1. The worked solution computes a × b by minors, dots it with c and takes the absolute value.
KEYWORDS: cross product, dot product, scalar triple product, absolute value, determinants, parallelepiped, volume, scalar triple product, box product, cross product, dot product, edge vectors

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
