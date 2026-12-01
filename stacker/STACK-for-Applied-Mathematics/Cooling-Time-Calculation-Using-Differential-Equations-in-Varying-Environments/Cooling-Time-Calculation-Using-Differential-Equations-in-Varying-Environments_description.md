GOAL: Apply Newton's law of cooling: set up and solve the equation, fit C and k from one cooling record, and predict how long a second cooling takes in warmer air.
DESCRIPTION: A body cools from θ11 to θ12 °C in time1 minutes in air at θR1; the question asks how long it takes to cool from θ21 to θ22 in air at θR2. In a table the student enters the differential equation (using diff(theta,t)), its general solution θ = ..., the constants C and k, and the time. That makes five boxes.
STRUCTURE: One tree `prt1` marks the five boxes in order, with weights 0.15, 0.15, 0.3, 0.2, 0.2. Each node continues only on a right answer, so the first wrong box ends the marking.
RANDOMIZATION: θR1 is from 22 to 32 in steps of 2; θ11 from 50 to 60 in steps of 2; θ12 is θ11 minus 2 to 10; time1 is 10 to 20 in steps of 2. θR2 is θR1 plus 10 to 30 in steps of 4; θ21 is θ11 plus 30 to 55 in steps of 5; θ22 is θ21 minus 2 to 20.
ANSWER TESTS: Equation: dθ/dt = k(θ − θR1). Solution: θ = θR1 + C e^(kt). C = θ11 − θR1. k = ln((θ12 − θR1)/(θ11 − θR1))/time1, a negative number. Time: ln((θ22 − θR2)/(θ21 − θR2))/k. All are compared by algebraic equivalence against exact log expressions.
FEEDBACK: A tick or a cross per box, with the weights above. There is no worked solution, only a plot of two cooling curves. Penalty 0.1.
KEYWORDS: Newton's law of cooling, first-order linear differential equations, exponential solutions, logarithms, fitting constants from data, Newton's law of cooling, differential equation, temperature, exponential decay, cooling time, model constant, ambient temperature

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
