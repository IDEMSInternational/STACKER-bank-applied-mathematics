GOAL: The student finds three unknown constants in a linear vector field so that its curl is zero.
DESCRIPTION: The student sees a field such as v = (x + 3y + a z) i + (b x - 3y - 2z) j + (4x + c y + 2z) k and types the values of a, b and c, each an integer, in three boxes.
STRUCTURE: Three independent boxes shown together, `ans1`..`ans3`, each with its own tree.
RANDOMIZATION: `aa`, `bb`, `cc` are nonzero integers from -5 to 5; they are the coefficients the field uses opposite a, b and c.
ANSWER TESTS: a = `bb`, b = `cc`, c = `aa`, each by algebraic equivalence.
FEEDBACK: 1 or 0 per box, with no specific messages. Penalty 0.1. The worked solution computes the curl components, sets each to 0 and reads off a, b, c.
KEYWORDS: curl of a vector field; partial derivatives; irrotational fields; solving simple linear conditions, curl, irrotational, vector field, constants, conservative, partial derivatives, vector calculus

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
