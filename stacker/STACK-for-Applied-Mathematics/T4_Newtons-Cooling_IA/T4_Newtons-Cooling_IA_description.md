GOAL: The student models cooling with Newton's law, finds the integration constant and the rate constant from one observation, and predicts a cooling time in different surrounding air.
DESCRIPTION: A body cools from theta11 to theta12 °C in time1 minutes in air at thetaR1 °C. The question asks how long it takes to cool from theta21 to theta22 °C in air at thetaR2 °C. The student enters, all in algebraic boxes: the ODE (typing diff(theta,t)); its general solution with constants k and C; C; k; and the time.
STRUCTURE: One tree, `prt1`, marks the five boxes in sequence: ODE 0.15, solution 0.15, C 0.3, k 0.2, time 0.2. It stops at the first wrong box.
RANDOMIZATION: `thetaR1` is drawn from 22 to 32 in steps of 2 and `theta11` from 50 to 60 in steps of 2. `theta12` is 2 to 10 lower than `theta11`, and `time1` is from 10 to 20 minutes. `thetaR2` is `thetaR1` plus 10 to 30, `theta21` is `theta11` plus 30 to 55, and `theta22` is 2 to 20 below `theta21`.
ANSWER TESTS: dtheta/dt = k(theta - thetaR1). theta = thetaR1 + C e^(kt). C = theta11 - thetaR1. k = ln((theta12 - thetaR1)/C)/time1, which is negative. Time = ln((theta22 - thetaR2)/(theta21 - thetaR2))/k. All are checked by algebraic equivalence against these exact forms.
FEEDBACK: A tick or cross after each labelled step. The penalty is 0.1. The general feedback is only a plot of two cooling curves, with no worked solution.
KEYWORDS: Newton's law of cooling; separable first-order ODE; exponential solution; using data to find constants; logarithms, Newton's law of cooling, differential equation, exponential decay, modelling, ambient temperature, rate constant, cooling time

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
