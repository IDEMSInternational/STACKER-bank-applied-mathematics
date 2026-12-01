GOAL: The student carries out Euler's method with a fixed step on an initial-value problem and records each step in a table.
DESCRIPTION: An initial-value problem y' = f(t, y) on [t0, tn] with y(t0) = y0 and a step h is given. The student fills one matrix with n+1 rows: iteration i, t_i, approximation w_i and f(t_i, w_i), keeping dp decimal places.
STRUCTURE: One matrix box and one tree `prt1` that checks selected rows.
RANDOMIZATION: One of the first nine problems of a list of ten (from Burden and Faires; the tenth, y^2/(1+t), is never drawn). n is 5 to 10, and the interval is lengthened by 1 when n >= 8. dp is 4 to 6. Three interior rows to be marked are picked at random.
ANSWER TESTS: Rows are compared with the teacher's rows by algebraic equivalence. The teacher's f values and w values are rounded to dp places, and each step uses the rounded values. t_i is kept exact (t0 + i h, a fraction such as 1/7). The last row is checked on its first three entries only.
FEEDBACK: Five checks of 0.2 each: row i = 0, three random interior rows, and the last row. Each shows the student's row with a tick or a cross. Penalty 0.1. No worked solution.
KEYWORDS: initial-value problems; Euler's method; step size; evaluating f(t, y); rounding to decimal places, Euler method, initial value problem, ODE, numerical solution, step size, iteration table, differential equation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
