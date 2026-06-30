>This guide explains how to build the SageLang compiler, runtime, standard library, tools, and supporting components from source.
>
>Whether you are compiling SageLang for development, testing, or production, this page describes the recommended build workflow.

---

# Overview

SageLang uses a CMake-based build system designed to support:

- Incremental builds
- Out-of-source builds
- Multiple build configurations
- Cross compilation
- Architecture-specific targets
- Developer tooling
- Continuous Integration

Whenever possible, perform builds outside of the source tree.

Recommended layout:

```
SageLang/
├── build/
├── compiler/
├── runtime/
├── stdlib/
├── tools/
├── examples/
├── tests/
└── docs/
```

---

# Build Configurations

SageLang supports multiple build configurations.

## Debug

Intended for compiler development.

Features:

- Debug symbols
- Assertions enabled
- Minimal optimization
- Extensive diagnostics

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

---

## Release

Optimized for production use.

Features:

- Full compiler optimizations
- Reduced binary size
- Maximum runtime performance

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

---

## RelWithDebInfo

Recommended for performance debugging.

```bash
cmake -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build
```

---

## MinSizeRel

Optimizes for binary size.

```bash
cmake -B build -DCMAKE_BUILD_TYPE=MinSizeRel
cmake --build build
```

---

# Using Ninja

Ninja is recommended for faster builds.

```bash
cmake -B build -G Ninja
cmake --build build
```

---

# Using Make

```bash
mkdir build

cd build

cmake ..

make -j$(nproc)
```

---

# Parallel Compilation

To maximize CPU utilization:

```bash
cmake --build build --parallel
```

or

```bash
make -j$(nproc)
```

---

# Cleaning the Build

Remove build artifacts:

```bash
rm -rf build
```

or

```bash
cmake --build build --target clean
```

---

# Installing

After building:

```bash
cmake --install build
```

The installation prefix may be customized:

```bash
cmake \
-B build \
-DCMAKE_INSTALL_PREFIX=/opt/sagelang
```

---

# Running the Compiler

Verify the build:

```bash
build/bin/sage --version
```

or

```bash
sage --version
```

Expected output:

```
SageLang x.y.z
```

---

# Cross Compilation

SageLang is designed to support cross compilation.

Example architectures include:

- x86
- x86_64
- ARM
- ARM64
- RV32
- RV64

Typical usage:

```bash
cmake \
-B build \
-DCMAKE_TOOLCHAIN_FILE=<toolchain-file>
```

Specific toolchain files are documented in the Cross Compilation section of this wiki.

---

# Build Options

The following CMake options may be available depending on your version of SageLang.

| Option | Description |
|---------|-------------|
| BUILD_TESTS | Build test suite |
| BUILD_EXAMPLES | Build example programs |
| BUILD_DOCS | Generate documentation |
| BUILD_TOOLS | Build development tools |
| BUILD_SHARED_LIBS | Build shared libraries |
| BUILD_STATIC_LIBS | Build static libraries |

Refer to the repository's top-level `CMakeLists.txt` for the definitive list of supported options.

---

# Build Artifacts

Typical build output:

```
build/

├── bin/
├── lib/
├── include/
├── tests/
├── examples/
└── CMakeCache.txt
```

The `bin` directory contains compiler executables and utilities.

---

# Development Workflow

A typical compiler development cycle:

```bash
git pull

cmake --build build

ctest

./build/bin/sage --version
```

---

# Running Tests

If tests are enabled:

```bash
ctest
```

Verbose output:

```bash
ctest --verbose
```

Run a specific test:

```bash
ctest -R parser
```

---

# Compiler Development

Compiler contributors should generally use:

- Debug builds
- Assertions enabled
- Sanitizers (where available)
- Unit tests
- Incremental compilation

This provides the best diagnostics when implementing new language features or fixing compiler bugs.

---

# Troubleshooting

## CMake Configuration Failed

Delete the build directory and configure again.

```bash
rm -rf build

cmake -B build
```

---

## Missing Library

Install the required development package using your operating system's package manager.

---

## Compiler Errors

Ensure you are using a supported version of GCC or Clang.

---

## Linker Errors

Perform a clean rebuild to ensure stale object files are removed.

---

## Build Appears Stuck

Verify:

- Available disk space
- Available RAM
- Compiler version
- CMake version

Large projects may take several minutes during the initial build.

---

# Best Practices

- Keep source and build directories separate.
- Prefer Ninja for faster incremental builds.
- Regularly update your local repository.
- Run the test suite after making compiler changes.
- Build in Release mode when benchmarking performance.

---

# Related Pages

- Installation
- First Program
- Repository Structure
- Compiler Architecture
- Cross Compilation
- Contributing