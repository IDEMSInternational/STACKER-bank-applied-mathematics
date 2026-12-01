GOAL: The student finds the area between the inner and outer loops of the limaçon r = 1 - 2·sinθ, as the outer-loop area minus the inner-loop area.
DESCRIPTION: The student is given r = 1 - 2·sinθ and a hint to use cos 2x = 1 - 2sin^2 x, and enters, in three algebraic boxes: (1) the area inside the inner loop; (2) the area inside the outer loop; (3) the area between the loops. Floats are not allowed.
STRUCTURE: Three boxes shown together, each with its own tree (`prt1`, `prt2`, `prt3`). Part 3 is A2 - A1, but each box is marked against its own key.
RANDOMIZATION: None: the values are fixed. `correct_choice` is drawn but not used.
ANSWER TESTS: A1 = (1/2)∫ from π/6 to 5π/6 of r^2 = π - 3√3/2. A2 = (1/2)∫ from 5π/6 to 13π/6 of r^2 = 2π + 3√3/2. A = π + 3√3. All are exact and accepted in any equivalent form (AlgEquiv).
FEEDBACK: For A1, reversed limits score 0 with a message, and so does differentiating r^2 (which gives 0). A2 and A have no mistake checks. The worked solution shows a JSXGraph plot, gives the limits from the zeros of r, and computes each integral.
KEYWORDS: polar area integral; zeros of r to locate loop limits; identity for sin^2, limacon, polar, inner loop, outer loop, area, integral

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
