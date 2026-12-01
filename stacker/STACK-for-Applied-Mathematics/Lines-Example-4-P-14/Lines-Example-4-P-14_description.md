GOAL: The student writes the lines through a given point that are parallel to one given line and perpendicular to another.
DESCRIPTION: Given a point (x1, y1), a line coef1*y + coef2*x = soln1 and a line coef1*x + coef2*y = soln2, the student enters (a) the equation of the line through the point parallel to the first, and (b) the equation of the line through the point perpendicular to the second. Each box takes an equation in x and y; floats are forbidden.
STRUCTURE: Two independent parts shown together, marked by `prt1` and `prt2`.
RANDOMIZATION: `x_cor`, `y_cor` integers from -5 to 5; `coef1`, `coef2` nonzero integers from -5 to 5 (so no slope is 0 or undefined); `soln1` from -5 to 5; `soln2` from -6 to 8.
ANSWER TESTS: (a) `ta1`: y = -(coef2/coef1)(x - x_cor) + y_cor, expanded; (b) `ta2`: y = (coef2/coef1)(x - x_cor) + y_cor. Both compared as equations with AlgEquiv.
FEEDBACK: (a) is right or wrong, no feedback. (b) recognises one mistake: using the negated slope without taking the reciprocal (slope coef1/coef2), scored 0 with a reminder that m1*m2 = -1. A worked solution rewrites each given line in slope-intercept form, reads off the slope, and applies y - y1 = m(x - x1). Penalty 0.1.
KEYWORDS: slope of a line from its equation; parallel lines have equal slopes; perpendicular slopes multiply to -1; point-slope form, parallel line, perpendicular line, slope, gradient, negative reciprocal, equation of a line, point-slope form

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
