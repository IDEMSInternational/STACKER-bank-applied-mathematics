GOAL: The student uses dot products of two 3D vectors to find the exact angle between them and its value in radians to two decimals.
DESCRIPTION: Vectors a and b with integer components are given. Part a: the student types a·b, a^2 and b^2. Part b: the exact angle θ as an arccos expression (a note explains acos and sqrt). Part c: θ in radians to 2 decimal places. Five algebraic boxes. Decimals are not allowed except in the last box.
STRUCTURE: Parts shown together. `prt1` marks the three dot products in a chain. `prt2` marks the exact angle and `prt3` the decimal.
RANDOMIZATION: All six components are integers from -15 to 15, never 0 or 1.
ANSWER TESTS: a·b, then a^2, then b^2: AlgEquiv, worth 0.4, 0.3 and 0.3, each checked only if the one before is right. Exact angle: AlgEquiv against acos(a·b/(|a||b|)). Decimal: AlgEquiv against the 2-decimal value. Otherwise, within ±0.005 for half marks.
FEEDBACK: An unrounded decimal close to the value gets 0.5 with "you forgot to round". There are no other messages. The worked solution computes the three dot products, the magnitudes and cos θ, then gives θ and its 2-decimal value. Penalty 0.1.
KEYWORDS: dot product, squared magnitude as a vector dotted with itself, magnitude, cosine formula for the angle between vectors, arccos, rounding, dot product, scalar product, angle between vectors, magnitude, arccos, radians, rounding, 3D vectors

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
