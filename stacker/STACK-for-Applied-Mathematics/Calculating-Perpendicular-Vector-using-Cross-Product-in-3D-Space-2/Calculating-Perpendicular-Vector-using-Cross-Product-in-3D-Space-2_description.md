GOAL: Use the cross product to produce a non-zero vector perpendicular to two given 3D integer vectors.
DESCRIPTION: Vectors a and b with small non-zero integer components are given; the student enters the i, j, k components of a non-zero vector u perpendicular to both, in three boxes.
STRUCTURE: One part with three boxes marked together by one tree named `ans1`; the first node checked is node 3 (the zero-vector check), then nodes 0, 1, 2.
RANDOMIZATION: a has components from −5..5, −6..5, −4..7, not 0; b's components from −5..5, −4..5, −9..9, not 0 and each different from a's matching component. A third vector c is also drawn but never used.
ANSWER TESTS: Any non-zero vector with zero dot product with both a and b gets the full mark; the model answer is a × b.
FEEDBACK: The zero vector scores 0 with "Your vector is 0, but you were meant to give a non-zero vector." Otherwise a vector failing either dot product scores 0, with "not orthogonal to vector a" and/or "not orthogonal to vector b". Penalty 0.1. The worked solution expands the 3×3 determinant into 2×2 minors and gives the components.
KEYWORDS: cross product as a 3 by 3 determinant, dot product, orthogonality, zero vector, cross product, perpendicular vector, orthogonal, non-zero vector, determinant, 3D vectors

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
