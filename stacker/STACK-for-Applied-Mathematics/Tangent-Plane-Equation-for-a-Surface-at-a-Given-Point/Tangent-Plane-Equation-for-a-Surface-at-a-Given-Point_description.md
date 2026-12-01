GOAL: The student writes the tangent plane to a level surface at a point, using the gradient as the normal vector.
DESCRIPTION: The student finds the tangent plane to the surface a x z^b - c x y - b x^c = K at the point [c, a, b], where K is shown as a number. One algebraic box, which takes the plane as an equation in x, y, z (the answer must be an equation).
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `a` is an integer from -5 to 5, never 0. `b` and `c` are each 1 or 2. The constant `const` is f evaluated at (1, a, 2), not at the point `pt` = [c, a, b].
ANSWER TESTS: `ans1` is tested for algebraic equivalence with `ta`, which is f_x(P)(x - c) + f_y(P)(y - a) + f_z(P)(z - b) = 0, with the partial derivatives taken at P = (c, a, b). Rearranged equations appear to be accepted. Decimals are refused. Scores 1 or 0.
FEEDBACK: No mistake is recognised and no hints are given. Penalty 0.1. The worked solution moves the constant across, takes the gradient, evaluates it at the point to get the normal, writes the point-normal equation and then an "equivalently" expanded form.
KEYWORDS: level surfaces; partial derivatives; gradient as a normal vector; point-normal equation of a plane, tangent plane, gradient, normal vector, level surface, partial derivatives, multivariable calculus, plane equation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
