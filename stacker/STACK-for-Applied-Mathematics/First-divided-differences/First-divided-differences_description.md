GOAL: The student finds the first divided difference [a,b] of a simple power function symbolically and evaluates it at two integers.
DESCRIPTION: Given f(x) (one of x/k, x^2/k, x^3/k, k x^2), the student types [a,b] = (f(b) - f(a))/(b - a) as an expression in a and b, then [xx, yy] for two given integers. Two algebraic boxes.
STRUCTURE: Two parts, each with its own tree; the second is the first evaluated at numbers, but it is marked against the key, not the student's first answer.
RANDOMIZATION: `aa` (k) is 1 to 3; `f_x` is one of the four forms; `xx` and `yy` are distinct non-zero integers from -5 to 5.
ANSWER TESTS: [a,b] simplified (for example (a^2 + ab + b^2)/k for x^3/k) by algebraic equivalence; [xx, yy] the same evaluated, by algebraic equivalence.
FEEDBACK: No feedback messages. A worked solution gives f(a), f(b), the quotient and the substitution.
KEYWORDS: divided differences; Newton interpolation; algebraic simplification, divided difference, Newton interpolation, numerical methods, first order, power function

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
