GOAL: The student finds the focus and directrix of a sideways-opening parabola given in expanded form.
DESCRIPTION: Given an expanded equation equivalent to (y - aa)^2 = 4pp(x - cc), the student enters the focus as two coordinates and the directrix as an equation. Three algebraic boxes; floats forbidden.
STRUCTURE: `prtA` marks the two focus coordinates; `prt4` marks the directrix. Shown together.
RANDOMIZATION: `aa` (y0) and `cc` (x0) integers from -5 to 5; `pp` an integer from -5 to 4, which includes 0.
ANSWER TESTS: Focus (cc + pp, aa), each coordinate AlgEquiv; directrix x = cc - pp, AlgEquiv on the equation.
FEEDBACK: `prt4` recognises y = cc - pp (scored 0) with the message "You used the variable x instead of y", which is backwards. `prtA` shows, for a wrong y-coordinate, a reminder of the sideways form and the focus, but it prints `parab_red`, never defined. The worked solution completes the square and reads off focus and directrix. Penalty 0.1.
KEYWORDS: parabola (y - y0)^2 = 4p(x - x0); completing the square; focus (x0 + p, y0); directrix x = x0 - p, parabola, focus, directrix, completing the square, vertex form, conic section

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
