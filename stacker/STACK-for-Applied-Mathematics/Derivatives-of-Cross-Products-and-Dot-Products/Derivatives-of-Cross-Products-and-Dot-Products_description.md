GOAL: The student finds the first and second time derivatives of the cross product, and the first derivative of the dot product, of two polynomial vector functions.
DESCRIPTION: A(t) = a t^p i + t^q j + d t k and B(t) = e t^r i - c j - f t k are given. In a numbered list the student enters (1) the i, j, k components of d/dt(A × B) in three boxes in brackets, (2) the components of d²/dt²(A × B) in three boxes, and (3) d/dt(A · B) in one box. All are expressions in t; decimals are refused.
STRUCTURE: Three parts shown together. Part 2 is marked against the derivative of the student's own part 1 first, so it follows through.
RANDOMIZATION: `aa1`, `cc1`, `dd1`, `aa2`, `cc2` are integers 1..5, `bb1` and `ee2` 2..5, `bb2` 2..6; `dd2` is drawn and unused.
ANSWER TESTS: Part 1: [`ans1`,`ans2`,`ans3`] against `ta1` by algebraic equivalence, all three together. Part 2: [`ans4`,`ans5`,`ans6`] against the derivative of the student's part 1, then against `ta2`. Part 3: `ans7` against `ta3` by algebraic equivalence.
FEEDBACK: Part 2 scores 1 when it is the derivative of the student's part 1, or when it equals the true second derivative; neither case shows a message. No mistakes are named. Penalty 0.1. The worked solution gives A × B, both derivatives, A · B and its derivative.
KEYWORDS: cross product, dot product, componentwise derivatives of vector functions, power rule, cross product, dot product, derivative, second derivative, vector function, differentiation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
