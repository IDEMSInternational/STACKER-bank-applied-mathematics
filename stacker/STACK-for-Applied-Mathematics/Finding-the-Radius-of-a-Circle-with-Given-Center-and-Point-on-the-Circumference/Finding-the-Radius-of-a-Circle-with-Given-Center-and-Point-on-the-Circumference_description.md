GOAL: The student computes a circle's radius as the distance from its centre to a given point on it.
DESCRIPTION: The student is given the centre O and a point P on the circle, and types the radius into one algebraic box. An exact form or a decimal is allowed.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `center` is two integers from -5 to 5. `point` has an x from -5 to 5 (meant to avoid 0 and the centre's coordinates) and a y from -5 to 5.
ANSWER TESTS: The key `radius` is the exact value sqrt(dx^2 + dy^2), accepted in any equivalent form (AlgEquiv). The tree also gives full marks to the value correct to 2 decimal places (NumDecPlaces 2) or to 1 decimal place (NumDecPlaces 1). A node for 3 decimal places is reached only after the 1-decimal node has passed.
FEEDBACK: The intended mistake, sqrt(dx + dy) (not squaring the differences), earns 0.25 with a reminder of the distance formula. The worked solution substitutes into the distance formula and gives the exact radius, or its value to 2 decimal places when it is not an integer.
KEYWORDS: distance formula between two points; radius of a circle, circle, radius, distance formula, centre, point, coordinates

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
