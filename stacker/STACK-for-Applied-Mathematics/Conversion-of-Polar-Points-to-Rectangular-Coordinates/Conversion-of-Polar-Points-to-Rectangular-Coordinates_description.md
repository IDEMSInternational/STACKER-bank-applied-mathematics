GOAL: Convert two points from polar to rectangular coordinates: one exactly with a standard angle, one to two decimal places with an integer angle in radians.
DESCRIPTION: (a) A polar point (r, θ) with r from 1 to 5 and θ a standard angle; the student enters x and y exactly, for example 3*sqrt(3)/2 and 3/2. (b) A polar point with integer r and integer θ in radians; the student enters x and y rounded to 2 decimal places. That makes four boxes, each with its own tree.
STRUCTURE: Two parts shown together, four independent one-node trees.
RANDOMIZATION: (a) `xa` is an integer 1 to 5; `aa` is one of 0, π/6, π/3, π/4, π/2, and `ya` is aa, π − aa or π + aa. (b) `xb` and `yb` are integers from −5 to 5, not 0, so the radius may be negative.
ANSWER TESTS: (a) xa·cos(ya) and xa·sin(ya) exactly, any equivalent form, decimals refused. (b) The values rounded to 2 decimal places (`ta_3p`, `ta_4p`), compared by algebraic equivalence, so only that exact rounded decimal matches. More or fewer places, or the exact form, are marked wrong.
FEEDBACK: Right or wrong only, penalty 0.1. The worked solution applies x = r cos θ, y = r sin θ to both points and gives (b) exactly and to 2 places.
KEYWORDS: polar coordinates, x as r times cosine and y as r times sine, exact trig values of standard angles, radians, rounding, polar coordinates, rectangular coordinates, Cartesian, conversion, cosine, sine, radians

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
