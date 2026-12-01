GOAL: The student finds the tangent line to a polynomial curve at a given x by computing the point, the slope as a limit of difference quotients, and then the line.
DESCRIPTION: The student is given y = aa*x^nn + bb and a point x = x0, and works through three guided steps: (1) f(x0), a number; (2) the slope m = lim_{h->0} (f(x0+h) - f(x0))/h, a number; (3) the equation of the tangent line, typed as an equation such as y = 4*x - 3. All three boxes are algebraic; floats are forbidden.
STRUCTURE: Three steps shown together, each with its own tree (`prt2`, `prt5`, `prt6`). No part is marked from an earlier answer; each is compared with its own model answer.
RANDOMIZATION: `abcissa` (x0) is an integer from -5 to 5; `aa` is a nonzero integer from -5 to 5; `bb` is an integer from -5 to 5; the power `nn` is 1, 2 or 3. With `nn` = 1 the curve is a line and is its own tangent.
ANSWER TESTS: f(x0): `ta_2` = expr(abcissa), any equivalent form (AlgEquiv). Slope: `ta_5`, the limit of the simplified difference quotient, any equivalent form. Line: `ta_6`, y = m(x - x0) + f(x0) expanded, compared as an equation with AlgEquiv.
FEEDBACK: No mistakes are recognised: each tree gives 1 or 0. `prt6` on a wrong line shows a hint to use the point-slope formula, written as "y - x0 = m(x - x0)". A worked solution follows the three steps, showing f(x0+h), the difference, the quotient, the limit and the line. Penalty 0.1.
KEYWORDS: tangent lines; derivative as the limit of a difference quotient; point-slope form of a line; evaluating polynomials, tangent line, slope, limit definition, difference quotient, derivative, point-slope form, equation of a line

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
