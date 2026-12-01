GOAL: The student finds, for five values of p, the interval of approximations p* whose relative error is at most 10^(-n), with endpoints rounded to a given number of significant figures.
DESCRIPTION: The student is shown a table of five values: a multiple of pi, a multiple of e, a multiple of 900, a multiple of 1500 and a multiple of sqrt(2). For each they type an interval as an inequality in p, the text giving the example "pmin <= p <= pmax". Five algebraic boxes.
STRUCTURE: Five independent parts, each with its own one-node tree.
RANDOMIZATION: `n` is 3 to 6; `nsf` (significant figures) is from n+1 to 8; the multipliers of pi, e and sqrt(2) are drawn from 1, 3/2, 2, ..., 19/2; the multipliers of 900 and 1500 from 1 to 8.
ANSWER TESTS: Each key is p >= pmin and p <= pmax with pmin, pmax = p(1 -/+ 10^(-n)) rounded to `nsf` significant figures, by algebraic equivalence; floats are allowed and must match the rounded endpoints.
FEEDBACK: No feedback beyond right or wrong. The worked solution uses a different definition (error relative to p*), giving endpoints p/(1+10^(-n)) and p/(1-10^(-n)), and labels them so that the interval reads backwards.
KEYWORDS: relative error; absolute value inequalities; significant figures; numerical approximation, relative error, interval, approximation, tolerance, significant figures, error bounds, numerical analysis

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
