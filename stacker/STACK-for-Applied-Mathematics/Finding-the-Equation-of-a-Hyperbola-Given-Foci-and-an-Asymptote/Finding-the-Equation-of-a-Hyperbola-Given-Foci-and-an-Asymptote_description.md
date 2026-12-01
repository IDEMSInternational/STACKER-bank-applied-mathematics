GOAL: The student finds the equation of a hyperbola that opens left and right, given its two foci and its asymptotes of slope ±2, by working out the centre, a and b.
DESCRIPTION: The student is given foci F1(bb - sqrt(aa), y1) and F2(bb + sqrt(aa), y2) and the asymptotes y - h = ±2(x - k), and types the hyperbola's equation into one algebraic box. Floats are not allowed.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `aa` is an integer from 2 to 5. `bb` is an integer from -5 to 5, not 0 and not aa^2. The foci's x-coordinates are bb ∓ sqrt(aa), so c = sqrt(aa). `focus1_y` and `focus2_y` are drawn separately, each an integer from -5 to 5 other than 0. The slope `coef` is fixed at 2.
ANSWER TESTS: The key `ta1` is the expanded equation b^2(x-h)^2 - a^2(y-k)^2 - a^2b^2 = 0, cleared of denominators, with h = bb, k = (y1+y2)/2, a^2 = aa/5 and b^2 = 4aa/5. Any algebraically equivalent equation is accepted (AlgEquiv). A second node accepts the standard form (x-h)^2/a^2 - (y-k)^2/b^2 = 1.
FEEDBACK: Swapping h and k scores 0 with the message that the centre's coordinates were interchanged. Swapping a and b is detected and scores 0, but no message is shown. The worked solution sets up a^2 + b^2 = c^2 and b = 2a, takes the centre as the midpoint of the foci, and writes the equation in standard form and in expanded form.
KEYWORDS: hyperbola in standard form; centre as midpoint of the foci; c^2 = a^2 + b^2; asymptote slope b/a, hyperbola, foci, asymptote, conic, centre, standard form, equation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
