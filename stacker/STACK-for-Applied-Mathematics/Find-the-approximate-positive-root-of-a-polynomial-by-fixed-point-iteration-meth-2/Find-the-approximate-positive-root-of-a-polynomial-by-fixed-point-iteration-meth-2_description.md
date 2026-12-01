GOAL: Rewrite a quadratic with one positive root as x = phi(x) using a square root, then run seven fixed-point iterations from x0 = 1 to six decimal places.
DESCRIPTION: The student is given f(x) = (x - aa)(x - bb) expanded. Step 1: type phi(x) with a square root. Step 2: type the iterates x1 to x7 from x0 = 1, each rounded to 6 decimal places. Eight boxes.
STRUCTURE: One tree per box, one mark each. The iterates are compared with the teacher's values, not with values from the student's phi or earlier iterates.
RANDOMIZATION: aa (the positive root) is an integer from 3 to 5; bb (the negative root) from -3 to -1.
ANSWER TESTS: phi(x) = sqrt((aa+bb)*x - aa*bb), any equivalent form. Each iterate is phi of the previous rounded iterate, rounded to 6 places, compared with the decimal key by AlgEquiv.
FEEDBACK: No mistake is recognised. A worked solution derives phi from x^2 = (aa+bb)x - aa*bb and computes each iterate.
KEYWORDS: fixed-point iteration; rewriting an equation as x = phi(x); square roots; rounding to decimal places, fixed point iteration, iteration function, phi(x), square root, positive root, quadratic, decimal places

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
