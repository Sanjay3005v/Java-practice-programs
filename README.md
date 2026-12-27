# Java Practice Programs

A collection of **166** Java practice programs organized into **21** packages under `src/`, covering foundational Java syntax, conditionals, loops, number problems, pattern printing, 1D/2D arrays, methods, and object-oriented basics.

## Tech Stack

- **Language:** Java (**JavaSE-21** configured in `.classpath` and `.settings/org.eclipse.jdt.core.prefs`)
- **Standard Library:** `java.util.Scanner` and core `java.lang` classes (no external dependencies)
- **IDE Configuration:** Eclipse Java Project (`.project` defines project `Java_programming`)

## Project Structure

```text
Java-practice-programs/
├── .classpath
├── .gitignore
├── .project
├── .settings/
│   ├── org.eclipse.core.resources.prefs
│   └── org.eclipse.jdt.core.prefs
└── src/
    ├── Decisions/           # 26 files — if/else, switch, math & decision logic
    ├── javaprogram_while/   # 12 files — while-loop exercises (ASCII, binary, factorial, palindrome)
    ├── returntype/          #  9 files — return types & method overloading
    ├── jan1/                #  9 files — Armstrong, Fibonacci, prime, perfect number/square
    ├── jan2/                #  7 files — happy, neon, sunny, Armstrong & prime numbers
    ├── jan3/                #  8 files — range-based prime/Fibonacci/Armstrong & patterns
    ├── jan4/                # 10 files — pyramids, star/number patterns & Xylem-Phloem
    ├── jan5/                #  2 files — array default references & digit sum
    ├── jan8/                # 13 files — 1D array traversal, min/max, halves & steel/worker logic
    ├── jan9/                #  5 files — array printing, right shift & cross-class main calls
    ├── jan10/               # 10 files — bubble sort, array reversal & partial sorting
    ├── Jan20/               #  8 files — array deletion, frequency, merging & 2nd min/max
    ├── Jan21/               #  4 files — duplicate, unique & element frequency checks
    ├── Jan22/               # 14 files — 2D arrays & matrix sums, transpose, diagonals
    ├── Jan23/               #  4 files — missing array elements & matrix multiplication
    ├── Jan24/               #  5 files — matrix printing, subarrays & minor diagonal product
    ├── Jan25/               #  1 file  — MoveNegativeValueToLeftOfArray
    ├── Jan27/               #  6 files — OOP basics, object creation & constructor chaining
    ├── Jan28/               #  1 file  — ObjectLaptop
    ├── Jan29/               #  4 files — subarray sums & pair-sum counting
    └── ArrayAssignments/    #  8 files — numbered array assignment exercises (Questions 20–29)
```

## Topic Highlights

- **Control Flow & Conditionals (`Decisions`, `javaprogram_while`):** Calculators, leap-year checks, quadratic roots, grading/salary/loan/discount calculators, decimal-to-binary conversion, palindrome, and spy numbers.
- **Number Programs & Patterns (`jan1`–`jan5`):** Prime numbers, Fibonacci series, Armstrong/happy/neon/sunny numbers, Xylem-Phloem numbers, and pyramid/star pattern designs.
- **1D & 2D Arrays (`jan8`–`jan10`, `Jan20`–`Jan25`, `Jan29`, `ArrayAssignments`):** Bubble sort, array merging, right-shifting, frequency/duplicate/missing-element detection, subarray sums, and matrix addition, multiplication, transpose, and diagonal operations.
- **Methods & OOP (`returntype`, `Jan27`, `Jan28`):** Method return types, method overloading, object instantiation, and constructor chaining.

> **Note:** A few files in `src/` are empty/starter placeholders (`ArrayAssignments/QuestionNo26.java`, `Decisions/upper_case.java`, `Jan29/Assignment29.java`, `returntype/assignment_dec23.java`, `returntype/Ecommerce.java`), and `Decisions/dec26.java` intentionally demonstrates an ambiguous method-overloading compile-time error (`//CTE`).

## Running the Programs

### Prerequisites

- **JDK 21** (or compatible JDK)

### Option 1: Run from Eclipse

1. Import the repository via **File > Import > Existing Projects into Workspace** (`.project` defines `Java_programming`).
2. Open any class containing a `main` method and run it as a **Java Application**.

### Option 2: Compile and Run via Command Line

Compile and run any individual program (for example, `jan1.ArmstrongNum`):

```bash
javac -d bin src/jan1/ArmstrongNum.java
java -cp bin jan1.ArmstrongNum
```
