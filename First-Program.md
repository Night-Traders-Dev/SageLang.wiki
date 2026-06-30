>Writing your first SageLang program is designed to be straightforward.
>This guide introduces the basic structure of a Sage source file, demonstrates how to compile and run a program, and explains what happens during compilation.
>

---

# Hello, World!

Create a file named:

```
hello.sage
```

Enter the following program:

```sage
print("Hello, World!")
```

Save the file.

---

# Compiling

Compile the program using the Sage compiler:

```bash
sage build hello.sage
```

If the compilation succeeds, an executable will be produced.

---

# Running

Execute the compiled program:

```bash
./hello
```

Expected output:

```
Hello, World!
```

---

# What's Happening?

Although the program contains only a single line, the compiler performs several stages before an executable is produced.

```
Source Code
      │
      ▼
 Lexer
      │
      ▼
 Parser
      │
      ▼
 Abstract Syntax Tree
      │
      ▼
 Semantic Analysis
      │
      ▼
 Optimization
      │
      ▼
 Code Generation
      │
      ▼
 Executable
```

Each of these stages is covered in detail within the **Compiler Architecture** section of this wiki.

---

# Source Files

Sage source files use the extension:

```
.sage
```

A project may consist of a single source file or hundreds of modules organized into directories.

Example:

```
MyProject/

├── src/
│   ├── main.sage
│   ├── math.sage
│   └── graphics.sage
│
├── assets/
│
├── tests/
│
└── Sage.toml
```

---

# Comments

Single-line comments begin with:

```sage
// This is a comment

print("Hello")
```

Multi-line comments:

```sage
/*
   This is
   a block comment.
*/
```

Comments are ignored by the compiler.

---

# Printing Output

The simplest way to display text is:

```sage
print("Hello")
```

Printing numbers:

```sage
print(42)

print(3.14159)

print(true)
```

Printing variables:

```sage
name = "Alice"

print(name)
```

---

# Variables

Variables store values.

Example:

```sage
name = "Alice"

age = 27

print(name)

print(age)
```

Variables are discussed extensively in the **Variables** chapter.

---

# Basic Expressions

Sage supports arithmetic expressions.

```sage
print(1 + 2)

print(5 * 10)

print(20 / 4)

print(9 - 2)
```

---

# Multiple Statements

Programs typically contain many statements.

Example:

```sage
print("Starting")

print("Loading")

print("Finished")
```

Statements execute sequentially unless control flow changes the execution order.

---

# Functions

Functions allow code reuse.

Example:

```sage
function greet(name)

    print("Hello")

    print(name)

end

greet("Alice")
```

Functions are covered in depth in the **Functions** chapter.

---

# Errors

If a program contains a mistake, the compiler reports an error before producing an executable.

Example:

```sage
print(
```

Example compiler output:

```
Error:
Expected ')' before end of file.
```

One of SageLang's design goals is to provide clear, actionable diagnostics whenever possible.

---

# Experiment

Try modifying the example.

Change:

```sage
print("Hello, World!")
```

to:

```sage
print("Welcome to SageLang!")

print("Learning is fun.")
```

Recompile and observe the output.

---

# What's Next?

Now that you've built and executed your first program, you're ready to begin learning the language itself.

Recommended reading order:

1. Language Basics
2. Lexical Structure
3. Variables
4. Data Types
5. Operators
6. Expressions
7. Control Flow
8. Functions
9. Modules

These chapters form the foundation for writing larger SageLang applications.

---

# Related Pages

- Getting Started
- Installation
- Building SageLang
- Language Basics
- Variables
- Functions
- Compiler Architecture