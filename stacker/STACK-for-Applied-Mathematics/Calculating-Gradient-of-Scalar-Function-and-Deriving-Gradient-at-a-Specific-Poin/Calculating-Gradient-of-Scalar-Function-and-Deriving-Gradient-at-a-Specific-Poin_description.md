GOAL: Compute the gradient of a three-variable polynomial field and evaluate it at a given integer point.
DESCRIPTION: The student is given φ = 3x^n y − y^m z. Part 1 asks for ∇φ as a vector written with i, j, k (for example 6*x*y*i + (3*x^2-z)*j - y*k). Part 2 asks for ∇φ at an integer point, again as a vector in i, j, k.
STRUCTURE: Two parts shown together, each with its own one-node tree; part 2 is not marked from part 1.
RANDOMIZATION: `n` and `m` are integers 1 to 5; `pt1`, `pt2`, `pt3` are integers from −5 to 5.
ANSWER TESTS: (1) `ta_1`, the gradient written as a sum with i, j, k, any equivalent form; (2) `ta_2`, its value at the point, any equivalent form. Decimals are refused.
FEEDBACK: Right or wrong only, penalty 0.1. The worked solution recalls the gradient formula and gives both answers.
KEYWORDS: partial derivatives, gradient of a scalar field, vectors written with i, j, k, evaluating at a point, gradient, grad, nabla, scalar field, partial derivative, vector calculus, evaluate at a point

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
