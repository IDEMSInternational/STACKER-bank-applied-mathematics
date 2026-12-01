GOAL: (none)
Source: applied-mathematics/top/STACK-for-Applied-Mathematics/Finding-the-limit-as-approaches-0-for-the-function.xml (not stated)

DESCRIPTION: 3 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 

RANDOMIZATION: - x0: decimalplaces(0.1+0.2*rand(1.0),2)
- av: decimalplaces(f(x0),rand([7,8,9]))
- n: one of 4, 5, 6
- ndp: one of 4, 5, 6

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer limit(f(x),x,a)
Part 2: algebraic answer box; counts as right: rounded to n significant figures; right answer significantfigures(num/den,n)
Part 3: algebraic answer box; counts as right: rounded to ndp decimal places; right answer decimalplaces(abs((av-ta2)/av),ndp)

FEEDBACK: Marking: penalty 0.1
