>The purpose of this chapter is to introduce the core concepts that every SageLang programmer should understand before writing larger applications.
>
>Unlike the previous tutorials, this section serves as part of the formal language reference and explains how Sage programs are structured.

---

# Philosophy

SageLang is designed around several guiding principles.

- Readable source code
- Predictable behavior
- High performance
- Native compilation
- Cross-platform portability
- Modern tooling
- Maintainable software
- Clear compiler diagnostics

The language encourages writing software that is easy to understand without sacrificing performance.

---

# Program Structure

Every Sage program is composed of one or more source files.

A simple project might look like:

```
MyProject/

├── src/
│   └── main.sage
│
├── assets/
│
├── tests/
│
└── Sage.toml
```

Larger applications may be divided into many modules and packages.

---

# Source Files

Sage source files use the extension:

```
.sage
```

Each file contains declarations such as:

- variables
- constants
- functions
- types
- structures
- modules

depending on the needs of the application.

---

# Statements

A program is composed of statements.

Examples include:

- variable declarations
- assignments
- function calls
- control-flow statements
- loops
- return statements

Statements execute in order unless control flow changes execution.

---

# Expressions

Expressions produce values.

Examples include:

Arithmetic

```sage
1 + 2
```

Comparison

```sage
x > y
```

Function calls

```sage
square(5)
```

Logical operations

```sage
a && b
```

Expressions may be combined to form more complex computations.

---

# Blocks

A block is a group of statements treated as a single unit.

Blocks are commonly used by:

- functions
- conditionals
- loops
- modules

Nested blocks introduce additional scope.

---

# Scope

Scope determines where identifiers are visible.

Common scopes include:

- global scope
- module scope
- local scope
- function scope

Variables declared inside a scope are generally accessible only within that scope unless explicitly exported or shared.

---

# Identifiers

Identifiers name program elements.

Examples include:

- variables
- functions
- modules
- types
- constants

Good identifiers should be descriptive and consistent.

Example:

```text
playerScore
windowWidth
networkManager
```

Avoid ambiguous names whenever possible.

---

# Naming Conventions

Although individual projects may define their own style, the recommended conventions are:

Variables

```text
camelCase
```

Functions

```text
camelCase
```

Types

```text
PascalCase
```

Constants

```text
UPPER_CASE
```

Modules

```text
lowercase
```

Maintaining consistent naming improves readability across large projects.

---

# Whitespace

Whitespace improves readability but generally does not change program semantics except where required by the language grammar.

Use consistent indentation throughout a project.

Recommended indentation:

- four spaces

Avoid mixing tabs and spaces.

---

# Comments

Single-line comments:

```sage
// comment
```

Block comments:

```sage
/-
   comment
-/
```

Comments should explain *why* code exists rather than restating what the code already makes obvious.

---

# Values

Programs manipulate values.

Common categories include:

- integers
- floating-point numbers
- booleans
- strings
- arrays
- objects
- user-defined types

Each value belongs to a type.

---

# Variables

Variables store values that may change during execution.

Example:

```sage
score = 100
```

Variables are covered in detail in the next chapter.

---

# Constants

Constants represent values that should not change after initialization.

Examples include:

- mathematical constants
- version numbers
- configuration values

Using constants improves readability and prevents accidental modification.

---

# Functions

Functions encapsulate reusable behavior.

Typical uses include:

- performing calculations
- organizing code
- hiding implementation details
- reducing duplication

Functions are documented in the **Functions** chapter.

---

# Modules

Modules organize related code into reusable units.

Benefits include:

- improved organization
- encapsulation
- namespace management
- reusable libraries

Large applications should be divided into multiple modules whenever practical.

---

# Error Handling

Robust software anticipates failure.

SageLang encourages developers to:

- validate inputs
- report meaningful errors
- recover when possible
- avoid silent failures

Dedicated error handling constructs are documented later in this reference.

---

# Memory Management

Every program allocates and releases memory.

The language and runtime work together to provide predictable behavior while minimizing overhead.

Implementation details are covered in the Runtime documentation.

---

# Compilation Model

Every Sage program follows the same compilation pipeline.

```
Source

↓

Lexical Analysis

↓

Parsing

↓

Abstract Syntax Tree

↓

Semantic Analysis

↓

Optimization

↓

Code Generation

↓

Executable
```

Each stage is documented in the Compiler Architecture section.

---

# Best Practices

New developers should strive to:

- write readable code
- use descriptive names
- keep functions focused
- organize code into modules
- document public APIs
- avoid unnecessary complexity

Readable software is easier to maintain than clever software.

---

# Next Steps

Continue learning the language by reading the following chapters in order:

1. Lexical Structure
2. Variables
3. Data Types
4. Operators
5. Expressions
6. Control Flow
7. Functions
8. Modules

These chapters form the foundation of the SageLang language reference.

---

# Related Pages

- First Program
- Lexical Structure
- Variables
- Data Types
- Functions
- Modules
- Compiler Architecture