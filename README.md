# Sudoku CSP Solver

A Python-based Sudoku solver using Constraint Satisfaction Problem (CSP) techniques, including backtracking search, AC-3 algorithm, and forward checking.

## Description

This program solves Sudoku puzzles of varying difficulties by modeling the problem as a CSP. It reads puzzle boards from text files and applies advanced algorithms to find solutions efficiently.

## Features

- **Multiple Difficulty Levels**: Easy, Medium, Hard, and Very Hard puzzles
- **CSP Algorithms**: Implements AC-3 for constraint propagation and forward checking during backtracking
- **Backtracking Search**: Uses Minimum Remaining Values (MRV) heuristic for variable selection
- **Interactive Menu**: User selects difficulty level via command-line interface

## Requirements

- Python 3.x
- No external libraries required (uses only standard library)

## How to Run

1. Ensure you have Python installed on your system.
2. Place the puzzle files (`easy.txt`, `medium.txt`, `hard.txt`, `veryhard.txt`) in the same directory as `test1.py`.
3. Run the program:
   ```
   python test1.py
   ```
4. Select a difficulty level (1-4) from the menu.
5. The program will display the original puzzle and the solved board.

## File Structure

- `test1.py`: Main solver script
- `easy.txt`: Easy difficulty Sudoku puzzle
- `medium.txt`: Medium difficulty Sudoku puzzle
- `hard.txt`: Hard difficulty Sudoku puzzle
- `veryhard.txt`: Very hard difficulty Sudoku puzzle
- `README.md`: This file

## Algorithm Overview

1. **Board Reading**: Reads 9x9 grid from text file (0 represents empty cells)
2. **Domain Initialization**: Each cell gets possible values (1-9 for empty, single value for filled)
3. **AC-3 Algorithm**: Reduces domains by enforcing constraints between neighboring cells
4. **Backtracking Search**:
   - Selects unassigned variable with fewest remaining values (MRV)
   - Tries values in order, applies forward checking
   - Recursively continues until solution found or backtracks
5. **Solution Output**: Converts domains back to board format and displays

## Puzzle File Format

Each puzzle file contains 9 lines with 9 digits each (0-9), where 0 represents an empty cell. For example:

```
530070000
600195000
098000060
800060003
400803001
700020006
060000280
000419005
000080079
```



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