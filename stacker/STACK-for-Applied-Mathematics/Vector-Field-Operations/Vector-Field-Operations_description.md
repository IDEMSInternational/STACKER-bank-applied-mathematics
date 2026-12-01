GOAL: The student computes the divergence and the curl of a polynomial vector field in three variables.
DESCRIPTION: F = (b x + a x z^c) i + (a x y) j + (b y^c z) k is given. Part a: the student types div F. Part b: the i, j and k components of curl F in three boxes. Four algebraic boxes, no decimals.
STRUCTURE: Two parts shown together. `prt1` marks the divergence. `prt2` marks the three curl components as one vector, all or nothing.
RANDOMIZATION: `a` is from {-2, -1, 1, 2, 3}, `b` from 1 to 5 and `c` from 1 to 5.
ANSWER TESTS: Divergence: AlgEquiv against b + a z^c + a x + b y^c (the code stores it factored). Curl: the vector [b c y^(c-1) z, a c x z^(c-1), a y], AlgEquiv, all or nothing.
FEEDBACK: No mistakes are recognised and there are no messages. The worked solution writes div F as del dot F and curl F as del cross F, with their results. Penalty 0.1.
KEYWORDS: partial derivatives, divergence as the del dot product, curl as the del cross product, vector fields in i j k form, divergence, curl, vector field, del operator, partial derivatives, vector calculus

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
