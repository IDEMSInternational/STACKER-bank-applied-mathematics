GOAL: The student solves a two-variable linear programme about producing two kinds of gadget by checking the corner points of the feasible region.
DESCRIPTION: Regular gadgets need 1 h assembly and 2 h finishing, premium ones 2 h and 1 h, with at most H hours for each operation, at most 7 gadgets a day, and profits $20 and $30. The formulation is shown; the student enters the number of regular and premium gadgets at the maximum and the maximum profit, three numeric boxes.
STRUCTURE: `prt1` marks the two counts (0.5 each, the second checked only if the first is right); `prt2` marks the profit. Shown together.
RANDOMIZATION: The hours H (`const1`) are 8, 10 or 12; the production cap is fixed at 7.
ANSWER TESTS: The key takes the largest profit among the origin, (0, H/2), (H/2, 0) and the two points where x + y = 7 meets each time constraint, AlgEquiv on each number. For H = 12 this gives (2, 5) and 190, which is right.
FEEDBACK: No feedback text. The general feedback lists Z at each candidate point, without values, and draws the lines, the region and the "optimal" point with JSXGraph.
KEYWORDS: linear programming; linear inequality constraints; feasible region; corner-point method; objective function, linear programming, optimisation, maximum profit, feasible region, constraints, corner points, objective function

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
