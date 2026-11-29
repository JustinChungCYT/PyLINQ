# `python.gram` Walkthrough
```
query_expression[expr_ty]:
    | a[asdl_comprehension_seq*]=query_from_clause+ "select" b=expression {
        _PyAST_GeneratorExp(b, a, EXTRA) }

query_from_clause[comprehension_ty]:
    | 'from' a=NAME 'in' b=expression c[asdl_expr_seq*]=query_where_clause* {
        _PyAST_comprehension(
            CHECK(expr_ty, _PyPegen_set_expr_context(p, a, Store)),
            b,
            c,
            0,      # is async = False
            # Allocate this AST node using the same memory-management mechanism as the rest of CPython.
            p->arena
        )
      }

query_where_clause[expr_ty]:
    "where" a=expression { a }
```

- Re-used existing `expression` PEG rule and its returned `expr_ty` expression AST node, `comprehension_ty` AST node (`_PyAST_comprehension` constructor), and `GeneratorExp` AST node (variant of `expr_ty`) + `_PyAST_GeneratorExp` constructor
- `c[asdl_expr_seq*]`: rule `query_where_clause` returns one `expr_ty`, c = `asdl_expr_seq*` -> [`expr_ty`, ...]

### `comprehension` Node
```
comprehension = (
    expr target,
    expr iter,
    expr* ifs,
    int is_async
)
```

### `query_expression[expr_ty]`
- `query_expression[expr_ty]`: the new grammar rule `query_expression` returns an `expr_ty` if succeeded.
- `expr_ty`: CPython's internal C type for expression AST node.
- `| a...`: this is one alternative that can satisfy `query_expression`
- `a[asdl_comprehension_seq*]=...`: Treat `a` as a pointer to an ASDL sequence of comprehension AST nodes.
- `expression`: existing Python grammar.
- `{ _PyAST_GeneratorExp(b, a, EXTRA) }`: `GeneratorExp(expr elt, comprehension* generators)`, so this evaluates to
```
GeneratorExp(
    elt=b,
    generators=a
)
```
i.e.
```
from s in students
where s.score > 80
select s

->

(
    s
    for s in students
    if s.score > 80
)
```


### `query_from_clause[comprehension_ty]`
- `_PyPegen_set_expr_context(p, a, Store)`: `a` is our query variable `s`, and by the `'from'` hard keyword, the parser gave us something like `Name("s", Load)`, but in `from s in students`, `s` is a binding target like `for s in students`, so we change `a` to have `Store` context.
- `CHECK(expr_ty, foo())`: call `foo()`, make sure it succeeded, and treat its result as an `expr_ty`.
- `b`: source iterable, so `from s in students` becomes `iter = Name("students")`
- `c`: `where` filters, so
```
where s.score > 80
where s.major == 'M1'

->

ifs = [
    s.score > 80,
    s.major == 'M1'
]
```