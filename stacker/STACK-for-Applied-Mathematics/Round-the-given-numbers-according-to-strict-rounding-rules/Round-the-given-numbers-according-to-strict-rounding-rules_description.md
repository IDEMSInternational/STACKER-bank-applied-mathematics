GOAL: (the authors' description, for now) Rounding numbers according to strict rounding rules typically rounding to a specified number of decimal places or significant figures while following well-defined rules:
Source: applied-mathematics/top/STACK-for-Applied-Mathematics/Round-the-given-numbers-according-to-strict-rounding-rules.xml (not stated)

DESCRIPTION: 3 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 

RANDOMIZATION: - t1: significantfigures(767452+rand(9876),6)
- t3: if is(t3=decimalplaces(t3,2)) then decimalplaces(t3+0.3+rand(1.0),3) else t3

ANSWER TESTS: Part 1: algebraic answer box; counts as right: rounded to 4 significant figures; right answer significantfigures(t1,4)
Part 2: algebraic answer box; counts as right: rounded to 3 decimal places; right answer decimalplaces(t2,3)
Part 3: algebraic answer box; counts as right: rounded to 2 decimal places; right answer decimalplaces(t3,2)

FEEDBACK: Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
