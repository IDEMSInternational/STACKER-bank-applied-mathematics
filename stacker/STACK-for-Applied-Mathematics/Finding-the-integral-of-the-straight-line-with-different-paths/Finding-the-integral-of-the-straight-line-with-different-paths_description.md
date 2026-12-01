GOAL: The student evaluates the line integral of a vector field from the origin along a parametric curve, along three axis-parallel segments, and along the straight diagonal, seeing that it depends on the path.
DESCRIPTION: The student is given F = (c x^b - a y) i - d x y z j + ed x z^c k and asked for the integral of F.dr from (0,0,0) to (pt,pt,pt): (1) along x = t^c, y = t^(c+1), z = t^(c+2); (2) along the segments to (pt,0,0), then (pt,pt,0), then (pt,pt,pt), one box per segment and one for the total; (3) along the straight line. Six algebraic boxes, each a number.
STRUCTURE: Three trees: `prt1` for the curve, `prt2` for the four boxes of path 2, `prt3` for the diagonal. The parts are independent.
RANDOMIZATION: `a` from -4 to 4, `b` and `c` 1 or 2, `d` and `ed` integers 1 to 25, `pt` 1 or 2.
ANSWER TESTS: Each answer is the exact value of the corresponding integral, by algebraic equivalence; decimals are forbidden.
FEEDBACK: Path 1 and path 3 show a short "check your calculations" message when wrong. In `prt2` the first two segments give 1 each (capped at 1), the third segment and the total add 0, and a total that equals the student's own three pieces added gets a message saying "you still get some points" while adding nothing. A worked solution parametrises each path and shows each integral.
KEYWORDS: line integrals of vector fields; parametrising curves and segments; dot product with dr; path dependence, line integral, vector field, work, path, parametrisation, segments

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
