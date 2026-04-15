# Sudoku CSP Solver - Backtracking Statistics Report

This report summarizes the backtracking performance for four Sudoku difficulty levels using the CSP solver with AC-3 and forward checking algorithms.

## Results Summary

| Difficulty | Backtracking Calls | Backtracking Failures | Comments |
|------------|-------------------|----------------------|----------|
| Easy      | 1                 | 0                    | Minimal backtracking required; the puzzle was solved with almost no exploration, indicating the AC-3 and forward checking effectively reduced the search space. |
| Medium    | 2                 | 0                    | Very low backtracking; the constraints were sufficient to guide the solution without significant trial-and-error. |
| Hard      | 7                 | 2                    | Moderate backtracking with some failures; the solver needed to explore a few branches but still found the solution efficiently. |
| Very Hard | 56                | 43                   | Significant backtracking required; many failed attempts before finding the correct path, showing the increased complexity and necessity of the backtracking algorithm for challenging puzzles. |

## Analysis

The results demonstrate that as puzzle difficulty increases, both the number of backtracking calls and failures rise exponentially. This is expected for NP-complete problems like Sudoku, where harder instances require more exhaustive search. The combination of AC-3 constraint propagation and forward checking helps minimize unnecessary exploration, but backtracking remains essential for the most difficult cases.

The solver successfully found solutions for all test cases, confirming the correctness of the CSP implementation.