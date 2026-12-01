GOAL: The student uses the anticommutativity of the cross product and the cyclic property of the scalar triple product to find triple products from u and v × w alone.
DESCRIPTION: u, w and v × w are given as vectors, and v is not given. The student computes u·(v×w), u·(w×v), and n·w·(u×v) for a given integer n. Three numerical boxes, integers only, no decimals.
STRUCTURE: The three parts are shown together, each with its own tree. Parts 2 and 3 are meant to follow from part 1 through the identities, but each is marked against its own key.
RANDOMIZATION: `a` is from -1 to -5, and `b` and `c` are from 1 to 5. Then u = [a,0,b], v = [0,b,c], w = [c,a,0]. `n` is ±2 to ±5. The triple product a(b^2 - ac) is never 0.
ANSWER TESTS: Each box is AlgEquiv against `ta1` = u·(v×w), `ta2` = -`ta1` and `ta3` = n·`ta1`. Box 1 also forbids the words determinant and invert, and requires lowest terms.
FEEDBACK: No mistakes are recognised: each part is right or wrong with no message. The worked solution does part 1 directly, uses the antisymmetry of the cross product for part 2, and uses the cyclic identity for part 3. Penalty 0.5 per try.
KEYWORDS: dot product, cross product, anticommutativity of the cross product, scalar triple product, cyclic permutation, scalar multiples, cross product, dot product, scalar triple product, vector identities, cyclic permutation, anticommutative, 3D vectors

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
