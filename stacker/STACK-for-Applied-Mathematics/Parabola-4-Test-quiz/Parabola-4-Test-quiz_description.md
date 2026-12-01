GOAL: The student finds the focus and directrix of a vertical-axis parabola given in expanded form.
DESCRIPTION: Given an expanded equation equivalent to (x - aa)^2 = 4pp(y - cc), the student enters the focus as two coordinates and the directrix as an equation. Three algebraic boxes; floats forbidden.
STRUCTURE: `prtA` marks the focus coordinates; `prt4` marks the directrix. Shown together.
RANDOMIZATION: `aa` (x0) and `cc` (y0) integers from -5 to 5; `pp` an integer from -4 to 4, which includes 0.
ANSWER TESTS: Focus (aa, cc + pp), each coordinate AlgEquiv; directrix y = cc - pp, AlgEquiv on the equation.
FEEDBACK: `prt4` has a "mistake" node with the message "You used the variable x instead of y". `prtA`'s feedback for a wrong second coordinate gives the sideways form and the focus (cc + pp, aa), wrong for this parabola, refers to a "question 1" that is not there, and prints `parab_red`, never defined. The worked solution completes the square and reads off the focus and directrix correctly. Penalty 0.1.
KEYWORDS: parabola with vertical axis; completing the square; vertex form (x-x0)^2 = 4p(y-y0); focus and directrix formulas, parabola, focus, directrix, vertex, completing the square, conic

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
