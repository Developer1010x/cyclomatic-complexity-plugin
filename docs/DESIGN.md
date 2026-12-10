# Design

The whole plugin is `src/CyclomaticComplexity.cpp`.

## Flow

```mermaid
flowchart TD
    A["clang -fplugin=CyclomaticComplexity.so"] --> B["CyclomaticComplexityAction: parse plugin arguments"]
    B --> C["Consumer receives the translation unit"]
    C --> D["Visitor finds function definitions in the main file"]
    D --> E["DecisionPointCounter walks each body"]
    E --> F["score = decision points + 1"]
    F --> G{"-o given?"}
    G -- yes --> H["write to file"]
    G -- no --> I["write to stdout"]
```

## How complexity is computed

For one function, McCabe's `M = E - N + 2P` with two-way decisions equals the
number of decision points plus one. `DecisionPointCounter::count` walks the
statement tree recursively and adds one for each node that `isDecisionPoint`
accepts: `if`, `for`, range-`for`, `while`, `do`, `case`, `catch`, `?:` (both
forms), `&&`, `||` and computed `goto`. It stops at a `LambdaExpr`.

## Decisions and trade-offs

| Decision | Why | Cost |
|----------|-----|------|
| Count on the AST, not a CFG | Much less machinery | The score follows source constructs: stacked `case` labels each count, a computed `goto` counts once, and unevaluated operands are counted |
| Clang plugin, not a standalone tool | Sees the code after preprocessing, with the build's own flags | Needs Clang, and a matching LLVM version |
| `RecursiveASTVisitor` to find functions, hand-written walk to count | The counter can stop at a lambda boundary | Two traversals to maintain |
| Main file only | Keeps header functions out of the report | Inline functions in your own headers are missed |
| Count each `case`, not the `switch` | A three-case `switch` is three paths beyond the default | A large flat `switch` scores high |
| Run after the main action | A normal compile still produces its usual output | None significant |
| Error on unknown arguments | A typo cannot produce an empty report that looks clean | None significant |
| Link no Clang libraries; match RTTI | The host `clang` already provides the symbols | The plugin is tied to the Clang it was built for |

## Known gap

The visitor keeps the `RecursiveASTVisitor` defaults, which do not visit
implicit code or template instantiations. So a template is reported once, and a
lambda's call operator never reaches `VisitFunctionDecl`. The counter skips the
lambda too, so its branches are counted nowhere, despite the source comment
saying the visitor will reach it. The `tests/cpp_features.cpp` case checks only
the enclosing function.
