# Requirements

## Purpose

Report the cyclomatic complexity of the functions in a C or C++ source file, from
inside a Clang compile, so that the analysed code is the code the compiler sees.
The project also exists as a way to learn how a compiler represents code.

## Users

- Developers who want per-function complexity for a C or C++ codebase, including
  one normally built with GCC.
- Readers learning how to write a Clang plugin and walk the AST.

## Functional requirements

All code references are to `src/CyclomaticComplexity.cpp`.

| ID | The plugin must | Where in the code |
|----|-----------------|-------------------|
| F1 | Load with `-fplugin=` under the name `cyclomatic-complexity` and run after the main compile action | `FrontendPluginRegistry::Add`, `getActionType` |
| F2 | Report functions that have a definition in the main file, and skip those in included headers | `VisitFunctionDecl` |
| F3 | Score each as decision points + 1 | `VisitFunctionDecl`, `DecisionPointCounter::count` |
| F4 | Count `if`, loops, `case`, `catch`, both `?:` forms, `&&`, `\|\|` and computed `goto`, but not `switch` or `default` | `isDecisionPoint` |
| F5 | Keep a lambda's branches out of the enclosing function's score | `count` |
| F6 | Print `line`, `complexity`, qualified `name`, tab-separated, to stdout | `HandleTranslationUnit` |
| F7 | Write to a file instead when given `-o <file>` | `ParseArgs`, `HandleTranslationUnit` |
| F8 | Print usage for `-help`, and fail the compile on an unknown argument | `ParseArgs` |

Reporting a lambda's own score is not implemented: see the limits in the
[README](../README.md#status-and-limits).

## Non-functional requirements

| ID | Requirement | How it is checked |
|----|-------------|-------------------|
| N1 | Scores match hand-derived values for C, GNU C and C++ | `run-tests.sh` against the `EXPECT:` annotations in `tests/` |
| N2 | LLVM 15 or newer | `CMakeLists.txt` stops the configure step on older versions; newer versions are not checked automatically |
| N3 | RTTI setting matches the LLVM build | `CMakeLists.txt` adds `-fno-rtti` when `LLVM_ENABLE_RTTI` is off |
| N4 | No second copy of LLVM's global state in the Clang process | `CMakeLists.txt` links no Clang or LLVM libraries; a load failure would show in `run-tests.sh` |
| N5 | A mistyped plugin argument does not pass as a clean result | By review of `ParseArgs`; no automated test |

There is no continuous integration in the repository; every check is run by hand.

## Environment

- LLVM/Clang 15 or newer with development headers; `build.sh` defaults to 18.
- CMake 3.20 or newer and a C++17 compiler.
- Bash for `build.sh` and `run-tests.sh`.
- The default paths assume a Debian/Ubuntu layout (`/usr/lib/llvm-<version>`).
  `CMakeLists.txt` has a macOS link option, but no macOS check is recorded.

## Out of scope

- A GCC plugin.
- Building a control-flow graph.
- Thresholds, or failing a build on high complexity.
- Metrics other than cyclomatic complexity.
- Functions defined in included headers.
