# 10.3 — Build Systems and Toolchain

> C++ has the most fragmented build-system landscape of any major language. CMake is the default; Bazel and Meson are alternatives; Conan and vcpkg manage dependencies. This chapter covers what to know to be productive without becoming a build-system expert.

## The compilation pipeline (refresher)

```
.cpp + .h ──preprocess──> .i ──compile──> .o (object file)
.o + .o + .a + .so ──link──> executable / library
```

Each `.cpp` is compiled separately. The linker stitches `.o` files together.

**Build systems** orchestrate this — figuring out which `.cpp` files to compile, with what flags, in what order, and how to link.

## CMake — the de facto standard

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.15)
project(myapp CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(myapp main.cpp util.cpp)

# Include directories
target_include_directories(myapp PRIVATE include)

# Link libraries
find_package(fmt REQUIRED)
target_link_libraries(myapp PRIVATE fmt::fmt)

# Compile options
target_compile_options(myapp PRIVATE -Wall -Wextra -Wpedantic)
```

### Build

```bash
mkdir build && cd build
cmake ..                          # configure
cmake --build .                   # build
```

### Out-of-source builds

Always build in a `build/` directory; never pollute the source tree:

```bash
cmake -B build -S .
cmake --build build
```

### Targets

Modern CMake (3.x+) is target-centric:

```cmake
add_library(mylib src/foo.cpp src/bar.cpp)
target_include_directories(mylib PUBLIC include)
target_link_libraries(mylib PUBLIC fmt::fmt)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE mylib)
```

`PUBLIC` / `PRIVATE` / `INTERFACE` control propagation: `PUBLIC` and `INTERFACE` flags propagate to consumers; `PRIVATE` doesn't.

### Generators

```bash
cmake -G "Ninja" -B build           # Ninja (fast, recommended)
cmake -G "Unix Makefiles" -B build  # Make
cmake -G "Visual Studio 17 2022" -B build  # MSVC
```

### Build types

```bash
cmake -DCMAKE_BUILD_TYPE=Debug -B build
cmake -DCMAKE_BUILD_TYPE=Release -B build
cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo -B build   # release with symbols
cmake -DCMAKE_BUILD_TYPE=MinSizeRel -B build       # small binary
```

For multi-config generators (VS, Xcode), pick at build time:

```bash
cmake --build build --config Release
```

## Dependency management

C++ has no built-in package manager. Options:

### vcpkg (Microsoft)

```bash
vcpkg install fmt
vcpkg install boost
```

CMake integration:

```cmake
find_package(fmt REQUIRED)
target_link_libraries(myapp PRIVATE fmt::fmt)
```

Pros: huge package selection; works on all platforms.

### Conan

```bash
conan install .
```

`conanfile.txt`:
```
[requires]
fmt/9.1.0
boost/1.81.0

[generators]
CMakeDeps
CMakeToolchain
```

Pros: profile-based; better for multi-platform CI.

### `FetchContent` (CMake)

```cmake
include(FetchContent)
FetchContent_Declare(fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG 9.1.0
)
FetchContent_MakeAvailable(fmt)
target_link_libraries(myapp PRIVATE fmt::fmt)
```

Built into CMake; downloads + builds at configure time. Simple but slower than pre-built packages.

### System packages

```bash
apt install libfmt-dev
brew install fmt
```

```cmake
find_package(fmt REQUIRED)
```

Easy but version-locked to your system.

### Header-only libraries

Many C++ libraries are header-only — just copy them into your include path. No build integration needed.

## Compile-time options

### Compiler flags

```cmake
target_compile_options(myapp PRIVATE
    -Wall -Wextra -Wpedantic
    -Werror
    -O2
)
```

### Compile definitions

```cmake
target_compile_definitions(myapp PRIVATE
    USE_FAST_PATH
    MY_VERSION="1.0"
)
```

Becomes `#define USE_FAST_PATH` etc.

### Standards

```cmake
target_compile_features(myapp PRIVATE cxx_std_20)
```

Or globally:

```cmake
set(CMAKE_CXX_STANDARD 20)
```

## Build flags reference

| Flag | Purpose |
|---|---|
| `-O0` | No optimization (default for Debug) |
| `-O2` | Standard optimization |
| `-O3` | Aggressive optimization |
| `-Os` | Optimize for size |
| `-Og` | Optimize but keep debug info usable |
| `-g` | Debug symbols |
| `-Wall -Wextra` | Useful warnings |
| `-Werror` | Treat warnings as errors |
| `-pedantic` | Strict standard conformance |
| `-fsanitize=...` | Runtime sanitizers |
| `-flto` | Link-time optimization |
| `-march=native` | Optimize for local CPU |
| `-fPIC` | Position-independent code (for `.so`) |
| `-pthread` | Link pthread |

## Cross-platform tips

- **`if(MSVC)` / `if(GNU)`** for compiler-specific flags.
- **`if(WIN32)` / `if(APPLE)` / `if(UNIX)`** for OS-specific.
- **`set(CMAKE_CXX_VISIBILITY_PRESET hidden)`** to control symbol visibility (Linux/Mac).

```cmake
if(MSVC)
    target_compile_options(myapp PRIVATE /W4)
else()
    target_compile_options(myapp PRIVATE -Wall -Wextra)
endif()
```

## Subprojects

For an in-tree library:

```cmake
project(MyApp)
add_subdirectory(libs/mylib)
add_subdirectory(src)
```

`libs/mylib/CMakeLists.txt`:

```cmake
add_library(mylib STATIC src/foo.cpp)
target_include_directories(mylib PUBLIC include)
```

Then in `src/CMakeLists.txt`:

```cmake
add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE mylib)
```

## Installation

```cmake
install(TARGETS myapp DESTINATION bin)
install(DIRECTORY include/ DESTINATION include)
```

```bash
cmake --install build --prefix /usr/local
```

For library distribution, use `install(EXPORT ...)` to generate CMake config files so downstream projects can `find_package(mylib)`.

## Testing integration

```cmake
include(CTest)
enable_testing()

add_executable(test_math test/test_math.cpp)
target_link_libraries(test_math PRIVATE mylib GTest::gtest_main)

add_test(NAME math_tests COMMAND test_math)
```

```bash
ctest --output-on-failure --test-dir build
```

## Ninja vs Make

Ninja is much faster than Make for large projects. Use it:

```bash
cmake -G Ninja -B build
cmake --build build
```

## Alternatives to CMake

- **Meson** — Python-style syntax; often cleaner than CMake.
- **Bazel** — Google's monorepo build; powerful for large codebases.
- **Buck2** — Meta's; similar to Bazel.
- **build2** — pure C++ project manager.
- **xmake** — Lua-based.

For new projects: CMake is the safe choice. The others have specific use cases.

## Common pitfalls

### 1. Mixing build types

If you compile with `-O2` and link with `-O0`-built libraries, you can get inconsistencies. Pick one build type per build.

### 2. Forgetting `target_link_libraries` for transitive deps

```cmake
add_library(lib1 lib1.cpp)
target_link_libraries(lib1 PUBLIC fmt::fmt)   # PUBLIC propagates

add_executable(app main.cpp)
target_link_libraries(app PRIVATE lib1)        # also gets fmt automatically
```

`PUBLIC` propagates; `PRIVATE` doesn't.

### 3. Hardcoded paths

```cmake
include_directories(/home/me/project/include)   # ← absolute path; portable failure
```

Use `target_include_directories(... PRIVATE include)` — relative to project root.

### 4. Modifying `CMAKE_CXX_FLAGS` globally

```cmake
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall")   # affects EVERYTHING
```

Prefer target-level options:

```cmake
target_compile_options(myapp PRIVATE -Wall)
```

### 5. Stale build cache

After significant changes, `rm -rf build` to start fresh. CMake's incremental detection isn't always reliable.

## A complete minimal CMake project

```
myproject/
├── CMakeLists.txt
├── include/
│   └── myproject/
│       └── foo.h
├── src/
│   └── foo.cpp
├── app/
│   └── main.cpp
└── test/
    └── test_foo.cpp
```

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.15)
project(myproject CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Library
add_library(myproject_lib src/foo.cpp)
target_include_directories(myproject_lib PUBLIC include)

# App
add_executable(myproject app/main.cpp)
target_link_libraries(myproject PRIVATE myproject_lib)

# Test
enable_testing()
find_package(GTest REQUIRED)
add_executable(test_myproject test/test_foo.cpp)
target_link_libraries(test_myproject PRIVATE myproject_lib GTest::gtest_main)
add_test(NAME basic COMMAND test_myproject)
```

## Quick reference

| Need | Action |
|---|---|
| Configure | `cmake -B build` |
| Build | `cmake --build build` |
| Build release | `cmake -DCMAKE_BUILD_TYPE=Release -B build` |
| Use Ninja | `cmake -G Ninja -B build` |
| Test | `ctest --test-dir build` |
| Install | `cmake --install build --prefix /usr/local` |
| Dependency | vcpkg, Conan, FetchContent, or system package |
| Per-target flags | `target_compile_options(target PRIVATE ...)` |
| Library propagation | `PUBLIC` vs `PRIVATE` vs `INTERFACE` |

Next: modern C++ style guide.
