GOAL: Find the Laplacian of a monomial in x, y, z by taking its gradient and then the divergence of that gradient.
DESCRIPTION: The student is given f = c x^b y^a z^c and enters (1) the three gradient components in separate boxes, (2) ∇²f as one expression.
STRUCTURE: Two parts shown together. Part 2 is marked against the divergence of the student's own gradient first, so it follows through from part 1.
RANDOMIZATION: `a` is one of −1, 0, 1, 2, 3 (so y may be absent or in a denominator); `b` is an integer 1 to 5; `c` an integer 1 to 10, used both as the coefficient and as the power of z.
ANSWER TESTS: (1) The list [ans1, ans2, ans3] must equal the gradient `ta1`, any equivalent form. (2) `ans4` gets the full mark if it equals the divergence of the student's gradient, or failing that the true Laplacian `ta2`.
FEEDBACK: As in the gradient-divergence-curl question. Matching the own-gradient divergence says so; matching only the true value says the gradient seems mistyped and "you still get some marks", though the score is the full 1. A wrong answer's feedback prints the student's answer and the divergence of their own gradient. Penalty 0.1. The worked solution gives the gradient components and the divergence.
KEYWORDS: partial derivatives, gradient, divergence, Laplacian as div of grad, power rule including negative and zero exponents, Laplacian, gradient, divergence, div grad, second partial derivatives, scalar field, vector calculus

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
