query_expression[expr_ty]:
    | a[asdl_comprehension_seq*]=query_from_clause+ "select" b=expression {
        _PyAST_GeneratorExp(b, a, EXTRA) }

query_from_clause[comprehension_ty]:
    | 'from' a=NAME 'in' b=expression c[asdl_expr_seq*]=query_where_clause* {
        _PyAST_comprehension(
            CHECK(expr_ty, _PyPegen_set_expr_context(p, a, Store)),
            b,
            c,
            0,
            p->arena
        )
      }

query_where_clause[expr_ty]:
    "where" a=expression { a }


- `query_expression[expr_ty]`: the new grammar rule `query_expression` returns an `expr_ty` if succeeded.
- `expr_ty`: CPython's internal C type for expression AST node.
- `| a[...] = ...`: this is one alternative that can satisfy `query_expression`