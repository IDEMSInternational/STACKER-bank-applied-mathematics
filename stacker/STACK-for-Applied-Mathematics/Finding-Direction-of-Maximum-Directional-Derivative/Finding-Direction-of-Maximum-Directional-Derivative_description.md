GOAL: The student finds the direction of maximum increase of a function of three variables at a point as its gradient, and the size of that maximum as the gradient's magnitude.
DESCRIPTION: The student is given f = a x^b y^d z^c and a point (c, a, b), and asks in what direction from that point the directional derivative is largest. They enter the i, j and k components of the direction in three boxes, then the magnitude of the maximum in a fourth. All boxes are algebraic and take exact values (no decimals).
STRUCTURE: Two trees, shown together. `prt1` marks the three components together; `prt2` marks the magnitude and gives follow-through credit from the student's own vector.
RANDOMIZATION: a is one of -5, -4, -3, -2, -1, 1; b is 1 or 2; c is -1 or -2; d is one of -2, -1, 1, 2. The point is (c, a, b), so no coordinate is zero.
ANSWER TESTS: Direction: the gradient at the point, [f_x, f_y, f_z], compared as a list by algebraic equivalence, all or nothing. Magnitude: sqrt of the gradient dotted with itself, any equivalent form.
FEEDBACK: A magnitude that equals the length of the student's own (wrong) vector earns 0.5 with a message that the magnitude is consistent but the direction is not. The worked solution finds the three partial derivatives, evaluates them at the point and computes the length of the gradient.
KEYWORDS: partial derivatives; gradient vector; directional derivative; magnitude of a vector, gradient, directional derivative, maximum rate of change, partial derivatives, magnitude, multivariable calculus, vector

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
