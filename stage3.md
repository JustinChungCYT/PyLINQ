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
An AST-to-AST pass written in Python (`ast.NodeTransformer`) and run between `ast.parse` and `compile`. It's easy to test, and it can be ported later to CPython's C AST optimizer (`Python/ast_preprocess.c`) so it runs automatically.

Since Stage 2, a query *is* a `GeneratorExp`, so the pass works on all generator expressions. Under the conditions below, merging is semantically safe for plain generator expressions too.

The pass has three parts, each extensible on its own:

1. **Pattern match (`is_filter_only`)**: `q2` is a filter of `q1` if
   - `q2` has exactly one `from` clause (`len(generators) == 1`, not async),
   - its source is `q1`: either `Name(q1)` or an inline query, `from t in (from s in ...) ...`,
   - its `select` is just its loop variable (`elt == Name(t)`).
2. **Data-flow / control-flow check (`can_merge`)**: only needed when the source is a `Name`. Within one scope:
   - `q1` is assigned exactly once, to a `GeneratorExp`, and loaded exactly once, as `q2`'s source. A generator can only be consumed once, so any other use would change what it sees.
   - `q1` isn't `global`/`nonlocal`, isn't referenced from a nested scope, and isn't deleted.
   - The definitions of `q1` and `q2` are in the same statement list (straight-line code, so `q1` always runs before `q2`).
   - `q1`'s `select` is a `Name` bound by one of its own `from` clauses (no projection).
   - **No name capture:** the free names of `q2`'s `where` clauses, apart from `t`, don't overlap with the loop variables of `q1`.
3. **Rewrite (`merge`)**: rename `t` to `q1`'s `select` variable in `q2`'s `where` clauses, and append them to the `ifs` of `q1`'s **last** `from` clause. Then replace `q2`'s value with `Name(q1)`, or, for an inline query, with the merged query itself. Repeat until nothing changes, so chains `q1 → q2 → q3` collapse.

### Why the semantics are preserved
- **Same evaluation order:** the original evaluates `c1`, then `c2` on each item `q1` yields. The merged query evaluates `c1`, then `c2`, in the same per-item order, so side effects happen in the same order.
- **Source timing unchanged:** the merged query stays where `q1` was defined, so `q1`'s source is still evaluated eagerly at the same point.
- **Filters still lazy:** `where` expressions run when the query is iterated, in both versions, so moving `q2`'s filters doesn't change which variables they see.

## Interface
- `find_mergeable(tree) -> list[Candidate]`: the analysis only (reports `q1`/`q2` names and line numbers).
- `merge_queries(tree) -> tree`: analysis plus rewrite.
- `./cpython/python.exe -m query_merge file.py [--apply]`: prints the candidates; with `--apply`, prints the merged code with `ast.unparse`.

## Out of scope (extension points)
- **`q1` projects (`select s.score`):** would need its `select` expression substituted into `q2`'s filters, or a walrus, to avoid evaluating it twice.
- **Across branches or loops:** handling `q1`/`q2` in different branches or loops needs a real control-flow graph, with dominance and reaching definitions.
- **Recognising queries only:** `GeneratorExp` can't tell a query from a hand-written generator expression. That would need an AST marker.
- **Automatic merging:** porting the pass to `ast_preprocess.c` would make `python file.py` merge without the CLI.

## How to Verify
`test_query_merge.py`, run with `./cpython/python.exe`:
- **Merged:**
  - the basic pair,
  - different loop variable names,
  - an empty `where` (pure alias),
  - an inline nested source,
  - a `q1` with several `from` clauses,
  - a chain of three queries.
- **Not merged:**
  - `q2` selects something other than its loop variable,
  - `q2` has two `from` clauses,
  - `q1` is used twice or reassigned,
  - `q1` is referenced from a nested function or declared `global`,
  - `q1` and `q2` are in different blocks,
  - name capture,
  - an async query.
- **Equivalence:** for every merged case, execute the original and the merged code. Both must give the same results, with side effects (logged inside `where`) in the same order.
