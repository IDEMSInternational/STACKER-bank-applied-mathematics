GOAL: The student finds the area of the surface formed by revolving the circle r = a·cosθ or r = a·sinθ about the line θ = π/2.
DESCRIPTION: The student is given the circle and the line θ = π/2, and types the surface area into one algebraic box. Floats are not allowed.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `a` is an integer from -5 to 5, not 0. `cos_sin` is cosθ or sinθ, chosen at random.
ANSWER TESTS: The key `ta` is 2π∫ from 0 to `beta1` of a^2·(cosθ or sinθ)·cosθ dθ, with `beta1` = |a|·π, accepted in any equivalent form (AlgEquiv).
FEEDBACK: Three mistakes, each scoring 0 with a message: reversed limits (checked by exact equality); the 2π left out; the negative of the key. The worked solution states the polar surface-of-revolution formulas, plots the circle, and integrates.
KEYWORDS: polar surface area of revolution; derivative of r; arc element sqrt(r^2 + r'^2); definite integration of trig products, surface of revolution, polar, circle, surface area, integral, rotation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
