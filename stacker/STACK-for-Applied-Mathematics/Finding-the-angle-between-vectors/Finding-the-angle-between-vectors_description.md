GOAL: The student finds the angle in degrees between two 3D vectors using the vector (cross) product, to two decimal places.
DESCRIPTION: The student is given a = vi·i + vj·j + vk·k and b = 2vi·i - vj·j + (vk/2)·k, and types the angle in degrees, to two decimal places, into one algebraic box.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `var_i` is an integer from 1 to 3, `var_j` is from 5 to 10, and `var_k` is minus an integer from 5 to 10.
ANSWER TESTS: The key `ta1` is |a×b|/(|a||b|)·180/π. It is accepted exactly (AlgEquiv) or correct to 2 decimal places (NumDecPlaces 2).
FEEDBACK: No mistakes are recognised. The worked solution computes |a|, |b| and a×b, writes sin θ = |a×b|/(|a||b|) and θ = arcsin of it, and then gives `ta1` as θ.
KEYWORDS: cross product; vector magnitude; sine of the angle as cross-product size over the product of lengths; radians to degrees, vectors, angle, cross product, vector product, magnitude, degrees, 3D

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
