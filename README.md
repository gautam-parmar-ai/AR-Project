# Automated Reasoning Project – TE + Tcons Prototype Solver

Student: Gautam Parmar (545120)

## What this program does
This Java program checks satisfiability of conjunctions of equalities / disequalities in:
- **TE**: equality with uninterpreted functions (congruence closure)
- **Tcons**: non-empty lists via `cons`, with selectors `car` and `cdr` (handled by generated axioms)

The solver reads one input file that may contain **multiple test cases**, separated by **blank lines**.
For each test case it prints one line: `SAT` or `UNSAT`, and also writes the same lines into an output file.

## Folder structure
- `src/` – source code (`Main.java`), compiled classes, and I/O files (`input.txt`, `output.txt`)

## Requirements
- Java **11+** (uses `Path.of`)

## How to compile
From the project root directory:
```bash
javac src/Main.java
```

## How to run
Run on a single file (default output is `src/output.txt`):
```bash
java src/Main src/input.txt
```

Run and explicitly choose output file:
```bash
java src/Main src/input.txt src/output.txt
```

## Input syntax
Each non-empty, non-comment line is one literal:
- equality: `eq(t1, t2)`
- disequality: `neq(t1, t2)`

Terms can be:
- variables (lowercase, e.g., `x`)
- constants (uppercase, e.g., `A`)
- function applications like `f(a)` or `cons(a,b)` (both `()` and `[]` are accepted).

Comments start with `#`.

## Constraints
- Maximum nesting depth for expressions: **10** (enforced at parse time)
