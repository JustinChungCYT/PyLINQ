# Stage 3: Query Merging (Optimization)
Detect when one query only filters the result of another, and merge its filter into the first query.

```python
q1 = (from s in students where s.score > 80 select s)
q2 = (from t in q1 where t.major == 'M1' select t)

# merged
q1 = (from s in students where s.score > 80 where s.major == 'M1' select s)
q2 = q1
```

## Design
An AST-to-AST pass in CPython's AST preprocessor (`Python/ast_preprocess.c`), which runs between parsing and the symbol table on every compile. `python file.py`, `import` and `compile()` merge queries automatically; plain `ast.parse()` does not (see Interface).

```
parser → C AST → _PyAST_Preprocess (constant folding, ..., query merging) → symtable → codegen → flowgraph
```

It isn't in CPython's data-flow analysis (`Python/flowgraph.c`): that works on the bytecode of one code object at a time, and each generator expression compiles to its own code object, so `q1`'s and `q2`'s filters are never in the same unit.

Since Stage 2, a query *is* a `GeneratorExp`, so the pass works on all generator expressions. Under the conditions below, merging is semantically safe for plain generator expressions too.

The pass has four parts:

1. **Pattern match (`qm_is_filter_only`)**: `q2` is a filter of `q1` if
   - `q2` has exactly one `from` clause (`len(generators) == 1`, not async),
   - its source is `q1`: either `Name(q1)` or an inline query, `from t in (from s in ...) ...`,
   - its `select` is just its loop variable (`elt == Name(t)`).
2. **Data-flow / control-flow check (`qm_only_used_by_q2`, `qm_can_merge`)**: the name checks are only needed when the source is a `Name`.
   - **`q1` and `q2` are in a function body.** Module and class variables can be read by code the compiler never sees, such as an importer (`grades.q1`) or a later REPL line, so they're never merged. Inline queries are anonymous, so they merge everywhere.
   - `q1` is assigned exactly once, to a `GeneratorExp`, and loaded exactly once, as `q2`'s source. A generator can only be consumed once, so any other use would change what it sees.
   - `q1` isn't `global`/`nonlocal`, isn't referenced from a nested scope, isn't deleted, and isn't bound any other way (parameter, `def`, `import`, `except ... as`, match pattern).
   - The definitions of `q1` and `q2` are in the same statement list (straight-line code, so `q1` always runs before `q2`).
   - `q1`'s `select` is a `Name` bound by one of its own `from` clauses (no projection).
   - **No name capture:** the free names of `q2`'s `where` clauses, apart from `t`, don't overlap with the loop variables of `q1`.

   **How the counts are collected:** as the preprocessor walks the tree, each module, class and function body counts the stores and loads of every name. Bindings other than `name = ...` count as two stores, so those names never merge. When a body ends, its counts are added to the enclosing body's, so a use in a nested function counts against `q1` too.
3. **Rewrite (`qm_merge`)**: rename `t` to `q1`'s `select` variable in `q2`'s `where` clauses, and append them to the `ifs` of `q1`'s **last** `from` clause. Then replace `q2`'s value with `Name(q1)`, or, for an inline query, with the merged query itself.
4. **Order: bottom-up.** A function's statement lists are queued during the walk and merged when the function body ends, once its counts are complete. Within each list, pairs are merged from the last statement to the first. Inline queries are merged right after their children are visited, so innermost first. A single pass then collapses a chain:
   ```python
   q1 = (from s in xs where c1 select s)
   q2 = (from t in q1 where c2 select t)
   q3 = (from u in q2 where c3 select u)
   # 1. merge (q2, q3): q2 gets c3, q3 = q2
   # 2. merge (q1, q2): q1 gets c2 and c3, q2 = q1
   ```
   Merging top-down would fail: after `(q1, q2)` merges, `q2 = q1` is no longer assigned a `GeneratorExp`, so `(q2, q3)` fails the data-flow check.

### Why the semantics are preserved
- **Same evaluation order:** the original evaluates `c1`, then `c2` on each item `q1` yields. The merged query evaluates `c1`, then `c2`, in the same per-item order, so side effects happen in the same order.
- **Source timing unchanged:** the merged query stays where `q1` was defined, so `q1`'s source is still evaluated eagerly at the same point.
- **Filters still lazy:** `where` expressions run when the query is iterated, in both versions, so moving `q2`'s filters doesn't change which variables they see.

## Interface
- `python file.py`, `import`, `compile()`: merge automatically.
- `ast.parse(src, optimize=1)`: returns the merged tree, e.g. `ast.unparse(ast.parse(src, optimize=1))` to see what merged.
- `ast.parse(src)`: returns the unmerged tree, as before.

## Out of scope (extension points)
- **Named queries at module or class level:** would need to know that no other code reads `q1`, which the compiler can't see.
- **Frame inspection:** `locals()`, `sys._getframe()` or a debugger can still read a merged `q1` inside a function. Fixing it would mean not merging in functions that call `locals()`.
- **`q1` projects (`select s.score`):** would need its `select` expression substituted into `q2`'s filters, or a walrus, to avoid evaluating it twice.
- **Across branches or loops:** handling `q1`/`q2` in different branches or loops needs a real control-flow graph, with dominance and reaching definitions.
- **Recognising queries only:** `GeneratorExp` can't tell a query from a hand-written generator expression. That would need an AST marker. In the standard library, only `Lib/test/test_grammar.py` is affected (inline merges of nested generator expressions).

## How to Verify
`./cpython/python.exe -m test test_query` (`cpython/Lib/test/test_query.py`, class `QueryMergeTests`):
- **Merged** (in a function unless noted):
  - the basic pair,
  - different loop variable names,
  - an empty `where` (pure alias),
  - a `q1` with several `from` clauses,
  - a chain of three queries,
  - a pair inside a nested block of a function,
  - an inline nested source (at module level).
- **Not merged:**
  - `q1` and `q2` at module level, or in a class body,
  - `q2` selects something other than its loop variable,
  - `q2` has two `from` clauses,
  - `q1` projects,
  - `q1` is used twice, reassigned, deleted, or a parameter,
  - `q1` is referenced from a nested function, declared `global`, or read in a `match` pattern,
  - `q1` and `q2` are in different blocks,
  - name capture,
  - `t` rebound inside the filter,
  - an async query.
- **Equivalence:** for every merged case, run the code and an unmergeable copy (each query's source wrapped in `iter()`). Both must give the same results, with side effects (logged inside `where`) in the same order.
- **Compiler path:** `compile()` of the basic pair produces one `<genexpr>` code object instead of two, and plain `ast.parse()` leaves the tree unmerged.
- **Regression:** the full suite, `./cpython/python.exe -m test -j8`.
