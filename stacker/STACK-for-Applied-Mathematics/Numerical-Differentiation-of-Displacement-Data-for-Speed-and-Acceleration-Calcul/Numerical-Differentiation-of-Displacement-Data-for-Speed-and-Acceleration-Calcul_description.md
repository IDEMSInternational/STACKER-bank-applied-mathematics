GOAL: The student estimates speed and acceleration from a table of times and displacements with given difference formulas, writing false where a formula cannot be applied.
DESCRIPTION: A table gives i, t (step 0.2 s) and s (m) for 7 to 11 points. With v_i = (-3s_i + 4s_(i+1) - s_(i+2))/(2h) and a_i = (s_(i-1) - 2s_i + s_(i+1))/h^2, the student fills a row matrix of speeds and a row matrix of accelerations, one entry per data point, rounded to 4, 5 or 6 decimal places, and types false where the formula needs data outside the table (the last two speeds, the first and last accelerations).
STRUCTURE: Two matrix boxes, each marked by its own tree (`prt1`, `prt2`), shown together.
RANDOMIZATION: Decimal places `dp1` from 4, 5, 6; acceleration `ac` a float from -9.8 to 9.8; initial speed `u` a float from 2 to 8; number of steps `n` from 6 to 10; the step `h` is fixed at 0.2 (a random step is computed and then overwritten). The displacements come from s = ut + ac*t^2/2 rounded to `dp1` places.
ANSWER TESTS: Each matrix is compared whole with AlgEquiv against values computed from the rounded table values and rounded to `dp1` places, with false in the impossible entries. No tolerance; one wrong entry makes the whole matrix wrong.
FEEDBACK: None beyond right or wrong; no worked solution.
KEYWORDS: numerical differentiation; one-sided three-point formula for velocity; central second difference for acceleration; rounding to decimal places, numerical differentiation, finite differences, velocity, speed, acceleration, displacement data, kinematics, data table

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
