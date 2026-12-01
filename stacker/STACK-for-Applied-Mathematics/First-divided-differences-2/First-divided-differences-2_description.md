GOAL: The student finds the divided difference [a,b,c] of f(x) = 1/x^2 symbolically and evaluates it at three integers.
DESCRIPTION: Given f(x) = 1/x^2, the student types [a,b,c] as an expression in a, b and c (the text calls it the "1st" divided difference), then [xx, yy, zz] for three given integers. Two algebraic boxes.
STRUCTURE: Two parts, each with its own tree; the second is marked against the key, not the student's first answer.
RANDOMIZATION: `xx`, `yy`, `zz` are distinct non-zero integers from -5 to 5. The function is fixed; `aa` is drawn but unused.
ANSWER TESTS: The key is ([b,c] - [a,b])/(c - a), simplified, with [b,c] computed as (f(c) - f(b))/(c - a); the numerical part substitutes the integers. Algebraic equivalence.
FEEDBACK: No feedback messages. A worked solution shows the formula, with the same denominator.
KEYWORDS: divided differences; Newton interpolation; rational functions; algebraic simplification, divided difference, second order, Newton interpolation, numerical methods, rational function

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
