GOAL: The student differentiates a vector field partially, component by component, with respect to x, to y, and the mixed second derivative.
DESCRIPTION: Given F = (aa*x^2*y - x^4) i + (e^(xy) - aa*y*sin x) j + (cc*x^2*cos y) k, the student enters dF/dx, dF/dy and d^2F/dxdy, each as one algebraic expression in i, j, k form. Floats forbidden.
STRUCTURE: Three parts shown together, each with its own tree (`prt1`, `prt2`, `prt3`); none is marked from another.
RANDOMIZATION: `aa` a nonzero integer from -3 to 3; `cc` a nonzero integer from -5 to 5. `bb` and `tt` are drawn but unused.
ANSWER TESTS: Each answer is the sum of the differentiated components times i, j and k, any equivalent form (AlgEquiv); the mixed derivative is 2aa*x i + (e^(xy) + xy*e^(xy) - aa*cos x) j - 2cc*x*sin y k.
FEEDBACK: No mistakes recognised; each part gives 1 or 0. The worked solution differentiates each component in turn.
KEYWORDS: vector fields in i, j, k form; partial derivatives; mixed second partial derivatives; product and chain rules with exp, sin, cos, vector field, partial derivative, mixed partial, multivariable calculus, vector calculus, differentiation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
