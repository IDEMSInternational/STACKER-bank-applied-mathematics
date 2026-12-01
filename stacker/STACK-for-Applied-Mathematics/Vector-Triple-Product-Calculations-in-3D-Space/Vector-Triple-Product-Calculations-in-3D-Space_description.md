GOAL: The student computes the scalar triple product of three 3D vectors in its three cyclic orders and sees that they agree.
DESCRIPTION: u = (a, 0, b), v = (1, 1, c) and w = (b, a, c) are given as row matrices. The student types u·(v×w), v·(w×u) and w·(u×v). Three numerical boxes, integers only.
STRUCTURE: Three parts shown together, each with its own tree. All three answers are equal, but each is marked against its own key.
RANDOMIZATION: `a` is from -2 to -9, `b` is 2, 4, 6 or 8, and `c` is from 1 to 7. The triple product is always negative, never 0.
ANSWER TESTS: Each box is AlgEquiv against its key (`ta1`, `ta2`, `ta3`), all computed with the question's own cross-product function. Box 1 forbids determinant and invert and requires lowest terms.
FEEDBACK: No mistakes are recognised and there are no messages. The worked solution expands each cross product as a 3×3 determinant and takes the dot product. Penalty 0.5.
KEYWORDS: cross product by a 3 by 3 determinant, dot product, scalar triple product, invariance under cyclic permutation, scalar triple product, box product, cross product, dot product, determinant, cyclic permutation, 3D vectors

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
