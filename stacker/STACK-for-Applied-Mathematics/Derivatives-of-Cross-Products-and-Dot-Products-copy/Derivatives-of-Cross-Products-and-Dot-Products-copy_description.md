GOAL: The student computes the first and second t-derivatives of the cross product, and the first derivative of the dot product, of two polynomial vector functions.
DESCRIPTION: A(t) = a t^p i + t^q j + d t k and B(t) = e t^r i - c j - f t k are given. The student enters a) the i, j, k components of d/dt(A × B) in three boxes, b) those of d²/dt²(A × B) in three boxes, and c) d/dt(A · B) in one box, all as expressions in t without decimals.
STRUCTURE: Three parts shown together, in paragraphs labelled a), b), c). Part b) is checked first against the derivative of the student's part a), so it follows through.
RANDOMIZATION: `aa1`, `cc1`, `dd1`, `aa2`, `cc2` are integers 1..5, `bb1` and `ee2` 2..5, `bb2` 2..6; `dd2` is drawn and unused.
ANSWER TESTS: a) [`ans1`,`ans2`,`ans3`] against `ta1` by algebraic equivalence, all three together. b) [`ans4`,`ans5`,`ans6`] against the derivative of the student's a), then against `ta2`. c) `ans7` against `ta3` by algebraic equivalence.
FEEDBACK: In b), matching the derivative of the student's own a) scores 1 and says it is the derivative of their first derivative, showing it. Matching the true second derivative when a) was wrong scores 1 and asks whether something was mistyped. Penalty 0.1. The worked solution gives A × B, both derivatives, A · B and its derivative.
KEYWORDS: cross product, dot product, componentwise derivatives of vector functions, power rule, cross product, dot product, derivative, second derivative, vector function, vector calculus

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
