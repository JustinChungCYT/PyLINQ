# Query Mering Optimization

## Format
```python
# needs to be wrapped in a function
def f(xs):
      q1 = (from s in xs where s.score > 80 select s)
      q2 = (from t in q1 where s.year == 'senior' select t)

# Result:
def f(xs):
    q1 = (s for s in xs
        if s.score > 80
        if x.year == 'senior')
    q2 = q1
    return list(q2)

# not merged
def f(xs):
      q1 = (from s in xs where s.year == 'senior' select s)
      q2 = (from t in q1 where t.major == 'ECE' select t.score)
```

Call stack when executing `test_merged()`:

```
test_merged()
  -> merged()
    -> ast.parse(src, optimize=1)
      -> compile(..., PyCF_ONLY_AST | PyCF_OPTIMIZED_AST)
        -> _PyCompile_AstPreprocess()
          -> _PyAST_Preprocess()
            -> astfold_mod(): Interactive_kind
              -> CALL_BODY()
                -> CALL_SEQ(astfold_stmt, stmt, ...)
                  -> astfold_stmt(): FunctionDef_kind
```

```
astfold_stmt(FunctionDef: f)
    ├─ qm_push_scope(function)
    ├─ astfold_arguments(...)
    ├─ astfold_body(f's body)
    │  └─ CALL_BODY(f's body)
    │     ├─ astfold_stmt(Assign: q1 = ...)
    │     ├─ astfold_stmt(Assign: q2 = ...)
    │     └─ astfold_stmt(Return: ...)
    │  └─ qm_record_block(f's body)
    └─ qm_pop_scope(function)
        └─ qm_merge_block(f's body)
```

inline-merge check happens in
```
case ASSIGN_kind:
    CALL(astfold_expr, expr_ty, node_->v.Assign.value);
```