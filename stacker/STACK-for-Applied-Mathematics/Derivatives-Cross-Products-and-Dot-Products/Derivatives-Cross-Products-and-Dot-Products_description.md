GOAL: The student differentiates the cross product of two polynomial vector functions once and twice, and their dot product once.
DESCRIPTION: Two vector functions are given, A(t) = a t^p i + t^q j + d t k and B(t) = e t^r i - c j - f t k, with random positive integer constants. The student enters (a) the i, j, k components of d/dt(A × B) in three boxes, (b) the components of d²/dt²(A × B) in three boxes, and (c) d/dt(A · B) in one box. Every box takes an expression in t; decimals are refused.
STRUCTURE: Three parts shown together. Part (b) is marked against the derivative of the student's own part (a) as well as against the true answer, so it follows through from (a).
RANDOMIZATION: `aa1`, `cc1`, `dd1`, `aa2`, `cc2` are integers 1..5, `bb1` and `ee2` 2..5, `bb2` 2..6. `dd2` (2..5) is drawn but never used.
ANSWER TESTS: (a) `prt1` compares the list [`ans1`,`ans2`,`ans3`] with `ta1` by algebraic equivalence: all three must be right. (b) `prt2` first checks [`ans4`,`ans5`,`ans6`] against the derivative of the student's (a); if not, against `ta2`. (c) `prt3` compares `ans7` with `ta3` by algebraic equivalence.
FEEDBACK: (b) scores 1 either when it is the derivative of the student's (a), or when it is right although (a) was wrong; the second case shows a message asking whether something was mistyped. No other mistakes are recognised. Penalty 0.1. The worked solution expands the cross product as a determinant, gives both derivatives and the dot product with its derivative.
KEYWORDS: cross product, dot product, differentiating vector functions componentwise, power rule, cross product, dot product, derivative, vector function, second derivative, componentwise differentiation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
