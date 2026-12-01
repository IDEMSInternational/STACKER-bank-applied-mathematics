GOAL: The student finds the area common to a circle r = a·cosθ and a limaçon r = b + c·cosθ, splitting the region at the ray where the curves meet.
DESCRIPTION: The student is given r = a·cosθ and r = b + c·cosθ, with a hint to solve r1 = r2 for the meeting ray. Then the student enters, in three algebraic boxes: (1) A1, the area between the circle and the rays π/2 and θ; (2) A2, the area between the limaçon and the rays θ and π; (3) the common area A. Floats are not allowed.
STRUCTURE: Three boxes shown together, each with its own tree (`prt2` for A1, `prt3` for A2, `prt1` for A). A is the sum of the two pieces, but each box is marked against its own key, independently.
RANDOMIZATION: `c` is -1, -2 or -3, `b` is 1, 2 or 3, and a = c - 2b. The meeting angle is always 2π/3.
ANSWER TESTS: A1 = 2·AA, where AA = (1/2)∫ from π/2 to 2π/3 of r1^2. A2 = 2·BB, where BB = (1/2)∫ from 2π/3 to π of r2^2. A = 2(AA + BB). All are exact and accepted in any equivalent form (AlgEquiv).
FEEDBACK: For A1 and for A2, four mistakes each score 0 with a message: reversed limits, the wrong curve, and differentiating either curve instead of integrating. A has no mistake checks. The worked solution has a JSXGraph sketch with the two pieces shaded, finds θ = 2π/3, uses the symmetry about the axis, and computes the integrals.
KEYWORDS: polar area integral; intersection of polar curves; symmetry about the polar axis; splitting a region along a ray, polar, area, circle, cardioid, intersection, common region, integral

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
