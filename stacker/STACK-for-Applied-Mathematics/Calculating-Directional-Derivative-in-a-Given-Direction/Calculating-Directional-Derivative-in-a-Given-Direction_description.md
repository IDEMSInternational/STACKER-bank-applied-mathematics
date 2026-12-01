GOAL: Find the directional derivative of a scalar field at a point in a given direction, as the gradient at the point dotted with the unit vector.
DESCRIPTION: The student is given φ(x,y,z) = aa x^n y z + bb x z^m, an integer point and a direction vector ax i + ay j + az k, and enters one value: ∇φ(point)·u.
STRUCTURE: One part, one box, one tree `prt1`.
RANDOMIZATION: `n` and `m` are integers 1 to 5; `aa`, `bb`, `ax`, `ay`, `az` are integers from -5 to 5, not 0; the point coordinates `pt1`, `pt2`, `pt3` are integers from -5 to 5 (0 allowed).
ANSWER TESTS: One box, compared with `ta` under algebraic equivalence. But `ta` is built from `ux: ax*norm_u` (and likewise `uy`, `uz`), which multiplies the direction by its length instead of dividing by it. So the key is |d| times (∇φ·d) instead of (∇φ·d)/|d|: |d|² times the true directional derivative.
FEEDBACK: Right or wrong only, penalty 0.1. The worked solution gives ∇φ in general and at the point, then calls `ta_3` the unit vector, though it is the scaled-up vector. Its last line dots the general gradient `ta_1` (not the value at the point) with the unscaled direction and sets that equal to `ta`.
KEYWORDS: partial derivatives; gradient; unit vector; dot product; directional derivative, directional derivative, gradient, unit vector, dot product, partial derivatives, scalar field, multivariable calculus

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
