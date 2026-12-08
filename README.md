# Aabid — C Programming Coursework

A collection of C programming coursework and practice exercises covering arrays, user-defined functions, sorting algorithms, strings, and foundational programming concepts.

## Repository Contents

| File / Folder | Description |
| --- | --- |
| `array.c` | Traverses an integer array, prints its elements, finds the maximum and minimum values, computes the total sum, and compares the first-half and second-half sums. |
| `loop.c` | Demonstrates user-defined functions in C (`add`, `sub`, `mul`, `div`) using different parameter and return-value combinations. |
| `selectionsort.c` | Implements the Selection Sort algorithm in C. |
| `strings.c` | Placeholder file for string manipulation exercises. |
| `basics.py` | Introductory Python basics script. |
| `practice/` | Additional C practice files (`abcd.c`, `basics.c`). |
| `.gitignore` | Ignores compiled C build artifacts (`*.o`, `*.out`, `*.exe`, `a.out`). |

## Prerequisites

Make sure you have **GCC** (GNU Compiler Collection) installed on your system:

```bash
gcc --version
```

## How to Compile and Run with `gcc`

### Linux / macOS

Compile a C source file into an executable and run it:

```bash
# Example: array.c
gcc array.c -o array
./array

# Example: loop.c
gcc loop.c -o loop
./loop

# Example: selectionsort.c
gcc selectionsort.c -o selectionsort
./selectionsort
```

To compile and run a file inside `practice/`:

```bash
gcc practice/basics.c -o practice/basics
./practice/basics
```

### Windows (MinGW / GCC)

```powershell
gcc array.c -o array.exe
.\array.exe
```

### Compiler Warnings (Recommended)

You can enable common compiler warnings with `-Wall -Wextra`:

```bash
gcc -Wall -Wextra array.c -o array
./array
```
