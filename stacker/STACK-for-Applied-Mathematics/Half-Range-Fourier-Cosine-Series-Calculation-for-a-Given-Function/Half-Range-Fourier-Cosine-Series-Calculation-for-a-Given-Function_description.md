GOAL: (none)
Source: applied-mathematics/top/STACK-for-Applied-Mathematics/Half-Range-Fourier-Cosine-Series-Calculation-for-a-Given-Function.xml (not stated)

DESCRIPTION: 8 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box; (4) one algebraic box; (5) one algebraic box; (6) one algebraic box; (7) one algebraic box; (8) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 
(4) 
(5) 
(6) 
(7) 
(8) 

RANDOMIZATION: - l: integer 2..7

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer a_0+sum(a[n]*cos(n*pi*x/l),n,1,inf)
Part 2: algebraic answer box; counts as right: any equivalent form; right answer 'integrate(f,x,c,ub)/l
Part 3: algebraic answer box; counts as right: any equivalent form; right answer ratsimp(integrate(f,x,c,ub)/l)
Part 4: algebraic answer box; counts as right: any equivalent form; right answer 'integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l)
Part 5: algebraic answer box; counts as right: any equivalent form; right answer ratsimp(integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l))
Part 6: algebraic answer box; counts as right: any equivalent form; right answer 'integrate(sin(n*pi*x/l)*f,x,c,ub)*(2/l)
Part 7: algebraic answer box; counts as right: any equivalent form; right answer 0
Part 8: algebraic answer box; counts as right: any equivalent form; right answer cof_0+sum(as[i]*cos(i*pi*x/l),i,1,3)

FEEDBACK: Part 1: mistake `ans2 = 'integrate(f,x,c,ub)/l`, scores 0.03; mistake `ans3 = ratsimp(integrate(f,x,c,ub)/l)`, scores 0.17; mistake `ans4 = 'integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans5 = ratsimp(integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l))`, scores 0.17; mistake `ans6 = 'integrate(sin(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans7 = 0`, scores 0.17; mistake `ans8 = cof_0+sum(as[i]*cos(i*pi*x/l),i,1,3)`, scores 0
Part 2: mistake `'integrate(f,x,c,ub)/l`, scores 0.03; mistake `ans3 = ratsimp(integrate(f,x,c,ub)/l)`, scores 0.17; mistake `ans4 = 'integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans5 = ratsimp(integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l))`, scores 0.17; mistake `ans6 = 'integrate(sin(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans7 = 0`, scores 0.17; mistake `ans8 = cof_0+sum(as[i]*cos(i*pi*x/l),i,1,3)`, scores 0
Part 3: mistake `ans2 = 'integrate(f,x,c,ub)/l`, scores 0.03; mistake `ratsimp(integrate(f,x,c,ub)/l)`, scores 0.17; mistake `ans4 = 'integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans5 = ratsimp(integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l))`, scores 0.17; mistake `ans6 = 'integrate(sin(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans7 = 0`, scores 0.17; mistake `ans8 = cof_0+sum(as[i]*cos(i*pi*x/l),i,1,3)`, scores 0
Part 4: mistake `ans2 = 'integrate(f,x,c,ub)/l`, scores 0.03; mistake `ans3 = ratsimp(integrate(f,x,c,ub)/l)`, scores 0.17; mistake `'integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans5 = ratsimp(integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l))`, scores 0.17; mistake `ans6 = 'integrate(sin(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans7 = 0`, scores 0.17; mistake `ans8 = cof_0+sum(as[i]*cos(i*pi*x/l),i,1,3)`, scores 0
Part 5: mistake `ans2 = 'integrate(f,x,c,ub)/l`, scores 0.03; mistake `ans3 = ratsimp(integrate(f,x,c,ub)/l)`, scores 0.17; mistake `ans4 = 'integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ratsimp(integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l))`, scores 0.17; mistake `ans6 = 'integrate(sin(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans7 = 0`, scores 0.17; mistake `ans8 = cof_0+sum(as[i]*cos(i*pi*x/l),i,1,3)`, scores 0
Part 6: mistake `ans2 = 'integrate(f,x,c,ub)/l`, scores 0.03; mistake `ans3 = ratsimp(integrate(f,x,c,ub)/l)`, scores 0.17; mistake `ans4 = 'integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans5 = ratsimp(integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l))`, scores 0.17; mistake `'integrate(sin(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans7 = 0`, scores 0.17; mistake `ans8 = cof_0+sum(as[i]*cos(i*pi*x/l),i,1,3)`, scores 0
Part 7: mistake `ans2 = 'integrate(f,x,c,ub)/l`, scores 0.03; mistake `ans3 = ratsimp(integrate(f,x,c,ub)/l)`, scores 0.17; mistake `ans4 = 'integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans5 = ratsimp(integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l))`, scores 0.17; mistake `ans6 = 'integrate(sin(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `0`, scores 0.17; mistake `ans8 = cof_0+sum(as[i]*cos(i*pi*x/l),i,1,3)`, scores 0
Part 8: mistake `ans2 = 'integrate(f,x,c,ub)/l`, scores 0.03; mistake `ans3 = ratsimp(integrate(f,x,c,ub)/l)`, scores 0.17; mistake `ans4 = 'integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans5 = ratsimp(integrate(cos(n*pi*x/l)*f,x,c,ub)*(2/l))`, scores 0.17; mistake `ans6 = 'integrate(sin(n*pi*x/l)*f,x,c,ub)*(2/l)`, scores 0.03; mistake `ans7 = 0`, scores 0.17; mistake `cof_0+sum(as[i]*cos(i*pi*x/l),i,1,3)`, scores 0
Marking: penalty 0.1; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
