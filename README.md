# Algorithms Problems (C++)

Nine small, independent console programs from a 2021 algorithms course, one per folder, each
a single `main.cpp`. They are separate exercises, not one application: build the file in the
folder you want and run it.

## Requirements
g++ or any C++11 compiler. No dependencies.

## Build and run
    g++ -std=c++11 -o prog "fibonacci with recursion/main.cpp" && ./prog

| Folder | Program | Input |
|---|---|---|
| `fibonacci with recursion` | nth Fibonacci, recursive | n |
| `fibonacci without recursion` | nth Fibonacci, iterative | n |
| `Fibonnaci by dynamic programming` | nth Fibonacci, table | n |
| `binary search with recursion` | binary search on a 5-element array | 5 numbers, target |
| `binary search without recursion` | the same, iterative | 5 numbers, target |
| `squential search` | linear search on a fixed array | target |
| `insertion sort` | insertion sort of 5 numbers | 5 numbers |
| `merge sort` | merge sort of a hardcoded array | none |
| `Matrix multiplications` | "multiplies" two matrices | rows, columns, both matrices |

## What it demonstrates
- Recursive, iterative and table-based solutions to the same problem
- Divide and conquer: merge sort, recursive binary search
- Quadratic sorting and searching over plain arrays
- Two-dimensional arrays and nested loops

## Notes
`Matrix multiplications` computes `m1[i][j] * m2[i][j]` element by element rather than a real
matrix product, so the output is not the mathematical result. Both binary search programs
return the value they found and print it as the "index". The folder really is spelled
`squential search`.

## Files
`*/main.cpp` - one per folder, each with its own `main()`.
