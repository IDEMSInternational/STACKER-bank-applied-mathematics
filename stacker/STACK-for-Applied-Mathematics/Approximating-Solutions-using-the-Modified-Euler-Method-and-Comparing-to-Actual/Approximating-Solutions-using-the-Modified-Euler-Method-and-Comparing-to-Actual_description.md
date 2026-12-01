GOAL: (none)
Source: applied-mathematics/top/STACK-for-Applied-Mathematics/Approximating-Solutions-using-the-Modified-Euler-Method-and-Comparing-to-Actual.xml (not stated)

DESCRIPTION: 2 parts: (1) one matrix box; (2) one matrix box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 

RANDOMIZATION: - dp: one of 5, 6, 7, 8
- n: one of 5, 6, 7, 8, 9, 10
- h: one of 0.1, 0.15, 0.2, 0.25, 0.3, 0.4, 0.45, 0.5, 0.6, 0.8, 0.75
- t0: one of 3/2, 2, 6/5, 7/5, 8/5, 5/4, 5/2
- y0: one of 1, 1/2, 3/2, 1/4, 1/3, 3/4, 2, 3/5, 6/5, 7/5, 8/5, 4/5, 5/2

ANSWER TESTS: Part 1: matrix answer box; counts as right: any equivalent form; right answer apply('matrix,ieusol)
Part 2: matrix answer box; counts as right: any equivalent form; right answer apply('matrix,table_error)

FEEDBACK: Part 1: mistake `ieumatrix[2]`, scores 0.15; mistake `ieumatrix[3]`, scores 0.15; mistake `ieumatrix[4]`, scores 0.15; mistake `salast = talast, where salast: makelist(ans1[n][i],i,1,3)`, scores 0.4
Part 2: mistake `table_error[2]`, scores 0.2; mistake `table_error[3]`, scores 0.2; mistake `table_error[4]`, scores 0.2; mistake `table_error[5]`, scores 0.2
Marking: penalty 0.1; partial credit for named mistakes
