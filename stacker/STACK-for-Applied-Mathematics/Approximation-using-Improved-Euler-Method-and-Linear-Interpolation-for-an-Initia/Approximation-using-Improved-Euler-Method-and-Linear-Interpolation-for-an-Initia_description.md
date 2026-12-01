GOAL: The student uses the improved Euler (Heun) method on an initial-value problem, then linearly interpolates the table at three points and finds the absolute errors against the exact solution.
DESCRIPTION: An initial-value problem with its exact solution and a step h is given. (a) One matrix with columns i, t_i, w_i, f(t_i, w_i), the predictor w~_i and f(t_(i+1), w~_i). (b) Three interpolated values and their absolute errors, six boxes. All to dp decimal places.
STRUCTURE: `prt1` (weight 7) checks the table. `prt2`, `prt3` and `prt4` each check one value, then its error only if the value is right. The keys come from the teacher's table.
RANDOMIZATION: One of the first nine problems of the Burden and Faires list. n is 5 to 10. dp is 4 to 6. Three interpolation points (one near t0, two near tn, each to 2 decimals). Three random interior rows are marked.
ANSWER TESTS: Rows are compared by algebraic equivalence. Here t_i is rounded to dp, and every value is rounded to dp before it is reused. The predictor is w_i + h f(t_i, w_i), and the corrector is w_i + h/2 (f(t_i, w_i) + f(t_(i+1), w~_i)). Interpolation and error keys are as in the Runge-Kutta question.
FEEDBACK: Table: 0.2 each for row 0, three random rows and the last row's first three entries. Interpolation: 0.6 for the value and 0.4 for the error. Ticks and crosses. Penalty 0.1. The general feedback only lists the nodes used for each interpolation.
KEYWORDS: initial-value problems; improved Euler predictor-corrector; linear interpolation; absolute error; rounding to decimal places, improved Euler, Heun method, initial value problem, ODE, linear interpolation, absolute error, numerical solution

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
