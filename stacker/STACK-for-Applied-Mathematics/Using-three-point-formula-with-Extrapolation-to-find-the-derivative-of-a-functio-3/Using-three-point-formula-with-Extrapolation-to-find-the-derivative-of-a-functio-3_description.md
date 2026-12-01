GOAL: The student estimates a polynomial's derivative at an integer point with the five-point central difference formula and a given step h.
DESCRIPTION: f(x) = c1 x^p - (c1+2) x + c4 is given, with a point x0 from 2 to 5 and h = c4/10 shown as a decimal. The student is asked to find f'(x0) "using the three-point formula with extrapolation", and the formula [-f(x+2h) + 8f(x+h) - 8f(x-h) + f(x-2h)]/(12h) is given. There is one algebraic box.
STRUCTURE: One part and one tree, `prt1`.
RANDOMIZATION: `c1` is an integer from 2 to 7. `c4` is from 1 to 8 but not 5, and sets h = `c4`/10. `pwr1` is an integer from 2 to 5. `x0` is from 2 to 5. `c2`, `pwr2`, `den1` and `den2` are drawn but never used.
ANSWER TESTS: AlgEquiv against the exact estimate `ta` gives full marks. Otherwise, AlgEquiv against the exact derivative `dfx` gives 0.7. Otherwise, NumDecPlaces with 2 places against `ta` gives full marks.
FEEDBACK: The exact derivative is meant to earn 0.7 with a message that it is not what was asked. A 2-decimal answer earns full marks with praise. The worked solution lists the four function values, puts them into the formula and simplifies. Penalty 0.1.
KEYWORDS: central difference formulas, step size, evaluating polynomials, numerical differentiation, decimal approximation, three-point formula, central difference, numerical differentiation, extrapolation, derivative estimate, polynomial, step size, finite differences

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
