GOAL: The student puts an expanded parabola equation into the form (x - x0)^2 = 4p(y - y0) by completing the square, then reads off its focus and directrix.
DESCRIPTION: Given an expanded equation equivalent to (x - aa)^2 = 4pp(y - cc), the student enters (1) the equation in the form X^2 = 4pY; (2) the focus as two coordinates and the directrix as an equation, with the general focus and directrix formulas recalled in the text. Four algebraic boxes; floats forbidden.
STRUCTURE: `prt1` marks the rewritten equation, `prtA` the focus, `prt4` the directrix. Shown together; none is marked from another.
RANDOMIZATION: `aa` (x0) and `cc` (y0) integers from -5 to 5; `pp` an integer from -4 to 4, which includes 0.
ANSWER TESTS: (1) (x - aa)^2 = 4pp(y - cc), AlgEquiv on the equation; (2) focus (aa, cc + pp), each coordinate AlgEquiv; directrix y = cc - pp.
FEEDBACK: `prt4` has a "mistake" node with the message "You used the variable x instead of y". `prtA`'s feedback for a wrong second coordinate gives the sideways form and the focus (cc + pp, aa), which is wrong for this parabola, and prints `parab_red`, never defined. The worked solution completes the square and reads off the focus and directrix correctly. Penalty 0.1.
KEYWORDS: parabola with vertical axis; completing the square; vertex form (x-x0)^2 = 4p(y-y0); focus and directrix formulas, parabola, focus, directrix, vertex form, completing the square, conic, standard form

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
