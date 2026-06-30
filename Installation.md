# Installation

>This guide explains how to install the SageLang compiler, runtime, and development tools.
>
>Whether you're building SageLang from source, cross-compiling for embedded systems, or contributing to the compiler itself, this page provides the recommended installation workflow.

---

# System Requirements

## Minimum Requirements

- 64-bit processor
- 4 GB RAM
- 2 GB free disk space
- Git
- CMake
- C compiler (GCC or Clang)

## Recommended

- 8+ GB RAM
- Ninja
- Python 3.10+
- LLVM/Clang
- Git LFS (if required)

---

# Supported Operating Systems

SageLang is designed to support multiple operating systems and processor architectures.

## Operating Systems

- Linux
- Windows
- macOS *(planned)*
- BSD *(planned)*

## Processor Architectures

- x86
- x86_64
- ARM
- ARM64
- RISC-V 32
- RISC-V 64

Additional architectures may be added in future releases.

---

# Installing Build Dependencies

## Ubuntu / Debian

```bash
sudo apt update

sudo apt install \
    build-essential \
    cmake \
    ninja-build \
    git \
    python3 \
    python3-pip \
    pkg-config
```

---

## Fedora

```bash
sudo dnf install \
    gcc \
    gcc-c++ \
    cmake \
    ninja-build \
    git \
    python3
```

---

## Arch Linux

```bash
sudo pacman -S \
    base-devel \
    cmake \
    ninja \
    git \
    python
```

---

## Alpine Linux

```bash
apk add \
    build-base \
    cmake \
    ninja \
    git \
    python3
```

---

## Windows

Recommended options:

- MSYS2
- Visual Studio 2022
- LLVM/Clang
- Ninja
- CMake

Ensure the compiler and CMake are available on your PATH.

---

## macOS

Using Homebrew:

```bash
brew install \
    cmake \
    ninja \
    git \
    llvm \
    python
```

---

# Cloning the Repository

Clone the latest source:

```bash
git clone https://github.com/Night-Traders-Dev/SageLang.git

cd SageLang
```

To update an existing checkout:

```bash
git pull
```

---

# Optional Components

Depending on your workflow, you may also want to install:

- LLVM
- Clang
- Doxygen
- Graphviz
- GDB
- LLDB
- Valgrind
- QEMU
- OpenOCD

These tools are useful for debugging, profiling, documentation generation, embedded development, and cross-platform testing.

---

# Embedded Development

For embedded targets you may also require vendor SDKs and cross-compilers.

Examples include:

- Raspberry Pi Pico SDK
- ARM GNU Toolchain
- RISC-V GNU Toolchain
- OpenOCD
- J-Link Software

Additional documentation is available in the Embedded Development section of this wiki.

---

# Verifying Your Environment

Verify that the required tools are installed:

```bash
git --version

cmake --version

python3 --version

gcc --version
```

or

```bash
clang --version
```

If each command reports a version number, your development environment is ready for the next step.

---

# Installing SageLang

After installing the required dependencies, continue to the build guide to compile the SageLang compiler and tools.

See:

- Building SageLang

---

# Common Installation Issues

## CMake Not Found

Install the latest version of CMake using your system package manager.

---

## Compiler Not Found

Ensure GCC or Clang is installed and available on your PATH.

---

## Git Not Found

Install Git using your operating system's package manager.

---

## Python Not Found

Install Python 3.10 or newer and verify it is accessible from the command line.

---

# Next Steps

After completing installation, continue with:

1. Building SageLang
2. Your First Program
3. Language Basics

Once SageLang has been built successfully, you are ready to begin writing applications and exploring the language.