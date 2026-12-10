# cyclomatic-complexity

![C++: Clang plugin](https://img.shields.io/badge/C++-Clang_plugin-00599C?logo=cplusplus&logoColor=white) ![LLVM: 18](https://img.shields.io/badge/LLVM-18-262D3A?logo=llvm&logoColor=white) ![Analyses: C and C++](https://img.shields.io/badge/Analyses-C_and_C++-555555) [![License: MIT](https://img.shields.io/badge/License-MIT-2EA44F)](LICENSE)

A Clang plugin that reports the [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity)
of the functions defined in the file being compiled (lambdas excepted, see
[Status and limits](#status-and-limits)). It runs as part of a normal compile, so
it sees exactly the code the compiler sees — after preprocessing, with
your real include paths and feature flags.

It analyses C and C++ that Clang can parse, including code written for GCC that
uses GNU extensions: statement expressions, `?:` with an omitted middle operand,
computed `goto`, case ranges, `__typeof__` and `__attribute__`. GCC extensions
that Clang does not implement, such as nested functions, are not supported.

## What it measures

Cyclomatic complexity is the number of linearly independent paths through a
function. On a control-flow graph it is:

```
M = E - N + 2P
```

`E` edges, `N` nodes, `P` connected components. For a single function `P = 1`,
and, when every decision is two-way, this reduces to an equivalent that is far
cheaper to compute:

```
M = (number of decision points) + 1
```

That equivalence is why this plugin walks the AST instead of building a CFG.

**Counted as decision points:** `if`, `for`, range-`for`, `while`, `do`, each
`case` label, `catch`, the ternary `?:`, the GNU `?:` binary form, the built-in
`&&` and `||`, and computed `goto`.

**Not counted:** the `switch` statement itself (its `case` labels are counted
instead), `default` (it is the already-existing fall-through path), `else`
(it adds no new path beyond its `if`), and non-logical binary operators.

Two counting conventions are worth knowing. Stacked labels (`case 1: case 2:`)
count once per label, while a case range (`case 0 ... 5:`) counts once. A
computed `goto` counts once however many labels it can reach.

## Requirements

- LLVM/Clang 15 or newer, with development headers (CMake rejects older versions)
- CMake 3.20+, Make or another CMake build tool, and a C++17 compiler
- A `clang` of the same major version as the LLVM the plugin is built against
- Bash, for the two scripts

On Debian/Ubuntu releases that package LLVM 18:

```sh
sudo apt install llvm-18-dev libclang-18-dev clang-18 cmake g++
```

The `clang-18` package installs the compiler as `clang-18`, not `clang`, so the
commands below use that name.

## Build

From the repository root:

```sh
./build.sh                  # or: LLVM_VERSION=17 ./build.sh
```

Produces `build/CyclomaticComplexity.so`. `build.sh` looks for LLVM under
`/usr/lib/llvm-<version>`; set `LLVM_DIR` and `CLANG_DIR` to the CMake package
directories if yours is elsewhere.

## Use

```sh
clang-18 -fsyntax-only -fplugin=build/CyclomaticComplexity.so yourfile.c
```

Output is `line`, `complexity`, `name`, tab-separated. C++ names are qualified
(`ns::Class::method`). For example (illustrative values):

```
12	7	process_input
45	3	main
```

Write to a file instead of stdout:

```sh
clang-18 -fsyntax-only -fplugin=build/CyclomaticComplexity.so \
      -Xclang -plugin-arg-cyclomatic-complexity -Xclang -o \
      -Xclang -plugin-arg-cyclomatic-complexity -Xclang report.txt \
      yourfile.c
```

The file is overwritten, not appended to, so give each source file its own
report. The only other plugin argument is `-help`, which prints the usage and
produces no report. Anything else is a compile error.

### Analysing a GCC codebase

The plugin needs Clang to parse the file, but the file can be GCC-flavoured.
Pass the same flags the GCC build uses. The output does not include the file
name, so run one file at a time:

```sh
for f in src/*.c; do
    echo "== $f"
    clang-18 -fsyntax-only -std=gnu11 -D_GNU_SOURCE -I./include \
          -fplugin=build/CyclomaticComplexity.so "$f"
done
```

Clang accepts most GCC flags. A handful of GCC-only options (`-fanalyzer`,
some `-mabi=` values) have no Clang equivalent and must be dropped.

## Tests

```sh
CLANG=clang-18 ./run-tests.sh
```

`CLANG` defaults to `clang`, and `PLUGIN` can point at a plugin outside
`build/`. The files in `tests/` carry 15 `EXPECT: <function> <complexity>`
annotations derived by hand. The annotation is the specification: if a test
fails, work out which side is wrong before changing either. Only annotated
functions are checked, and Clang's exit status is ignored.

## Status and limits

- Only functions **defined in the main file** are reported. Functions from
  included headers are skipped, which is what makes the output readable.
- A function template, or a member of a class template, is reported once, from
  the template definition, not once per instantiation.
- **Lambdas are not scored.** A lambda gets no line of its own, and the branches
  in its body are not added to the enclosing function either. Block (`^{ }`)
  bodies are left out in the same way.
- Only the function body is walked, so branches in constructor member
  initialisers and default arguments are not counted.
- Branches inside unevaluated operands, such as `sizeof(a && b)`, are counted.
- For a function produced by a macro, the line number can refer to the macro
  definition, which may be in a header.
- If the `-o` file cannot be opened, an error is printed but the plugin does not
  fail the compile.
- The plugin requires Clang. It cannot load into GCC — the two have entirely
  different plugin APIs, and a GCC version would be a separate implementation
  against GIMPLE.

## Documentation

- [Requirements](docs/REQUIREMENTS.md)
- [Design](docs/DESIGN.md)

## History

This began as a college project in 2024, written to understand how compilers
work from the inside — specifically how a compiler represents code once it has
stopped being text and become a tree. Cyclomatic complexity was the excuse: it
is a small enough metric that the interesting part is not the arithmetic but
the AST walk needed to gather it, and the questions it forces are the real
ones. What counts as a branch? Why is a `switch` not one decision but several?
Where does a lambda's control flow belong?

The original is in `Sneha1m/llvm2024Projects` (PR #1). It mixed the libclang C
API and the Clang C++ AST API in one file, with the C half unreferenced and its
header never included, and hardcoded a macOS Homebrew path in CMake. It did not
build.

This is a rewrite of the working half, brought up to LLVM 18, corrected where
the original counted wrong, and given tests. The 2024 code is worth diffing
against `src/` — the gap between the two is most of what the project taught.

## Licence

MIT

---

Built by **S. Prajwall Narayana** · [Portfolio](https://sprajwallnarayana.vercel.app) · [GitHub](https://github.com/Developer1010x)
