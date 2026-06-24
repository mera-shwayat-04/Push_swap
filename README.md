# Push_swap

*This activity has been created as part of the 42 curriculum by mshowaia.*

## Description

Push_swap is an algorithmic sorting project developed in C. The goal is to sort a list of integers stored in two stacks (`a` and `b`) using a limited set of operations while minimizing the total number of instructions generated.

The project focuses on algorithm optimization, computational complexity, and choosing the most efficient sorting strategy depending on the input configuration.

The program analyzes the given stack and generates the smallest possible sequence of Push_swap operations required to sort the numbers in ascending order.

## Features

* Sorting integers using two stacks and restricted operations.
* Handling invalid inputs, duplicated values, and integer overflow cases.
* Implementing multiple sorting strategies with different complexity levels:

  * Simple algorithm: O(n²)
  * Medium algorithm: O(n√n)
  * Complex algorithm: O(n log n)
  * Adaptive algorithm based on input disorder.
* Optimizing the number of generated operations.
* Benchmark mode to analyze:

  * Input disorder percentage.
  * Selected strategy.
  * Total number of operations.
  * Operation statistics.

## Allowed Operations

The program uses a limited set of stack operations:

* `sa`, `sb`, `ss` → Swap operations
* `pa`, `pb` → Push operations between stacks
* `ra`, `rb`, `rr` → Rotate operations
* `rra`, `rrb`, `rrr` → Reverse rotate operations

## Algorithm Strategies

### Simple Strategy (O(n²))

A basic sorting approach used for small or nearly sorted inputs.
It focuses on simplicity and provides a baseline comparison with more advanced algorithms.

### Medium Strategy (O(n√n))

A chunk-based approach that divides the input into smaller ranges and processes them efficiently to reduce the number of operations.

### Complex Strategy (O(n log n))

An optimized sorting strategy designed for large inputs with better scalability and performance.

### Adaptive Strategy

The default strategy of the program.

It calculates the disorder level of the input stack and selects the most suitable algorithm:

* Low disorder → Faster linear approach.
* Medium disorder → Chunk/range-based sorting.
* High disorder → Advanced sorting algorithm.

## Compilation

Clone the repository:

```bash
git clone <repository_url>
cd push_swap
```

Compile the project:

```bash
make
```

Clean object files:

```bash
make clean
```

Remove all generated files:

```bash
make fclean
```

Recompile:

```bash
make re
```

## Usage

Run the program with a list of integers:

```bash
./push_swap 4 67 3 87 23
```

The program outputs the sequence of operations needed to sort the stack.

### Select a specific strategy:

Simple:

```bash
./push_swap --simple 5 4 3 2 1
```

Medium:

```bash
./push_swap --medium 5 4 3 2 1
```

Complex:

```bash
./push_swap --complex 5 4 3 2 1
```

Adaptive:

```bash
./push_swap --adaptive 5 4 3 2 1
```

## Benchmark Mode

Benchmark mode provides information about the sorting process:

```bash
./push_swap --bench 4 67 3 87 23
```

Example output:

```
[bench] disorder: 40.00%
[bench] strategy: Adaptive
[bench] total_ops: 13
```

## Error Handling

The program displays:

```
Error
```

when receiving invalid input, including:

* Non-integer arguments.
* Duplicate numbers.
* Values outside the integer range.

## Complexity

| Strategy | Complexity                |
| -------- | ------------------------- |
| Simple   | O(n²)                     |
| Medium   | O(n√n)                    |
| Complex  | O(n log n)                |
| Adaptive | Depends on input disorder |

## Technical Concepts

This project helped develop skills in:

* Algorithm design and optimization.
* Big-O complexity analysis.
* Stack data structures.
* Memory management in C.
* Problem solving under constraints.
* Performance benchmarking.

## Resources

* Big-O notation and algorithm complexity analysis.
* Stack data structure concepts.
* Sorting algorithm references.
* C programming documentation.

## AI Usage

AI tools were used as a learning assistant for:

* Understanding algorithm concepts.
* Reviewing ideas and possible optimizations.
* Improving documentation.

All implemented code was reviewed, tested, and understood before integration.

## Authors

* mshowaia
