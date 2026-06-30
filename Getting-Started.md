>Welcome to SageLang!
>
>This guide will help you install SageLang, write your first program, build it, and understand the basic project layout.

---

# Prerequisites

Before installing SageLang, ensure your system has:

- Git
- CMake (latest recommended)
- A C11/C17 compatible compiler (GCC or Clang)
- Python 3.10+ (for tooling)
- Make or Ninja
- A supported operating system

Supported platforms include:

- Linux
- Windows
- macOS (planned)
- Raspberry Pi
- ARM64
- x86
- x86_64
- RISC-V (RV32 & RV64)

---

# Obtaining SageLang

Clone the repository:

```bash
git clone https://github.com/Night-Traders-Dev/SageLang.git
cd SageLang
```

---

# Building SageLang

A typical build looks like:

```bash
mkdir build
cd build

cmake ..

make -j$(nproc)
```

or with Ninja:

```bash
cmake -G Ninja ..
ninja
```

The build process compiles:

- Sage compiler
- Runtime
- Standard library
- Toolchain
- Utilities

---

# Verifying the Installation

Verify your installation:

```bash
sage --version
```

Expected output:

```
SageLang x.y.z
```

---

# Your First Program

Create a file named:

```
hello.sage
```

Example:

```sage
print("Hello, World!")
```

Compile:

```bash
sage build hello.sage
```

Run:

```bash
./hello
```

Expected output:

```
Hello, World!
```

---

# Project Layout

A typical Sage project:

```
MyProject/
│
├── src/
│   └── main.sage
│
├── include/
│
├── assets/
│
├── tests/
│
├── build/
│
├── Sage.toml
│
└── README.md
```

Large projects may also include:

```
docs/
examples/
scripts/
libs/
```

---

# Basic Compiler Commands

Display help:

```bash
sage --help
```

Display version:

```bash
sage --version
```

Compile a file:

```bash
sage build main.sage
```

Run a project:

```bash
sage run
```

Clean build artifacts:

```bash
sage clean
```

Initialize a project:

```bash
sage init
```

---

# IDE Support

SageLang is designed to integrate with modern editors.

Recommended editors include:

- Visual Studio Code
- Vim
- Neovim
- Emacs
- CLion
- JetBrains IDEs

Language Server Protocol (LSP) support provides:

- Syntax highlighting
- Autocomplete
- Hover documentation
- Go to definition
- Find references
- Diagnostics
- Refactoring

---

# Repository Structure

The repository is divided into several major components:

```
compiler/
runtime/
stdlib/
examples/
tests/
docs/
tools/
scripts/
```

Each directory is documented separately within this wiki.

---

# Learning Path

New users are encouraged to read the following pages in order:

1. Installation
2. Building SageLang
3. First Program
4. Language Basics
5. Variables
6. Types
7. Functions
8. Modules
9. Standard Library

---

# Where to Go Next

After completing this guide, continue with:

- Installation
- Building SageLang
- Hello World
- Language Basics

These pages introduce the language fundamentals before exploring more advanced topics such as modules, concurrency, optimization, and compiler internals.

---

Welcome to the SageLang community, and happy coding!