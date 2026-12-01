GOAL: The student estimates the derivative of sin, cos or tan at pi/d with the five-point central difference formula and step h = pi/(2d).
DESCRIPTION: The student is asked to find f'(x0) for f(x) = sin x, cos x or tan x at x0 = pi/d, using "the three-point formula with extrapolation" with h = pi/(2d). The formula [-f(x+2h) + 8f(x+h) - 8f(x-h) + f(x-2h)]/(12h) is given. There is one algebraic box for the estimate. The text does not say whether an exact form or a decimal is wanted, nor how many decimals.
STRUCTURE: One part and one tree, `prt1`.
RANDOMIZATION: `trig` is sin, cos or tan. `den1` is an even number from 2 to 32, `x0` is pi/`den1`, and `h` is pi/(2·`den1`).
ANSWER TESTS: AlgEquiv against the exact simplified estimate `ta` gives full marks. Otherwise, AlgEquiv against the exact derivative `dfx` gives 0.7. Otherwise, NumDecPlaces with 2 places against `ta` gives full marks.
FEEDBACK: The exact derivative earns 0.7 with a message that it is not what was asked. An estimate correct to 2 decimals earns full marks with praise. Any other answer earns 0 with no message. The worked solution lists the four function values, puts them into the formula, simplifies, and gives the value to 2 decimals. Penalty 0.1.
KEYWORDS: central difference formulas, step size, exact trig values at multiples of pi, numerical differentiation, simplification of trig expressions, three-point formula, central difference, numerical differentiation, extrapolation, derivative estimate, trigonometric function, step size, finite differences

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
