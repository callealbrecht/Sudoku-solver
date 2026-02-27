Sudoku Solver

# Overview

This project solves a standard 9x9 Sudoku puzzle by formulating it as a binary Integer Linear Programming (ILP) problem.
The model is built in Python using the Gurobi optimization solver.

# Approach
Each cell-digit combination is represented as a binary decision variable:
- x[r, c, d] = 1 if cell (r, c) contains digit d+1
- 0 otherwise

Constraints enforce:
- Each cell contains exactly one digit
- Each digit appears once per row
- Each digit appears once per column
- Each digit appears once per 3x3 subgrid

The model is solved as a feasibility problem.

# Features
- Complete ILP formulation
- Automated solution extraction
- Optional uniqueness check by excluding a previous solution

# Technologies Used
Python
Gurobi Optimizer
