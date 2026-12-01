GOAL: (none)
Source: applied-mathematics/top/STACK-for-Applied-Mathematics/Q4_Bernoulli-DE_IA.xml (not stated)

DESCRIPTION: 4 parts: (1) one dropdown box; (2) one algebraic box; (3) one algebraic box; (4) one algebraic box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 
(4) 

RANDOMIZATION: - a: integer -4..4, not 0
- n: integer -3..3, not 0, 1
- m: integer -3..3, not 0
- icx: one of 1/2, 1, 1/3, 2/3, 3/4, 2
- icy: integer 0..5, not 0

ANSWER TESTS: Part 1: dropdown answer box; counts as right: the right option
Part 2: algebraic answer box; counts as right: any equivalent form; right answer 'diff(u,x)+(1-n)*P*u=(1-n)*Q
Part 3: algebraic answer box; counts as right: any equivalent form; right answer lhsgs=rhsgs+k
Part 4: algebraic answer box; counts as right: any equivalent form; right answer ev(gs,k=intcons)

FEEDBACK: Part 2: mistake `'diff(u,x)+(1-n)*P*u=(1-n)*Q`, scores 0.15; mistake `ans3 = lhsgs=rhsgs+k`, scores 0.5; mistake `ans4 = ev(gs,k=intcons)`, scores 0.2
Part 3: mistake `ans2 = 'diff(u,x)+(1-n)*P*u=(1-n)*Q`, scores 0.15; mistake `lhsgs=rhsgs+k`, scores 0.5; mistake `ans4 = ev(gs,k=intcons)`, scores 0.2
Part 4: mistake `ans2 = 'diff(u,x)+(1-n)*P*u=(1-n)*Q`, scores 0.15; mistake `ans3 = lhsgs=rhsgs+k`, scores 0.5; mistake `ev(gs,k=intcons)`, scores 0.2
Marking: penalty 0.1; partial credit for named mistakes
