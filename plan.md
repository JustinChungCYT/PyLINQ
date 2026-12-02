# Goal
(Assume single-thread) This is a project aimed to integrate the declarative query capabilities directly into the Python language. The project needs to support querying over lists. The following example shows a complete query operation when the project is finisehd:

```python
# specify the data source
scores = [97, 92, 81, 60]

# define the query expression
scoreQuery = (
    from score in scores
    where score > 80
    select score
)

# execute the query
for s in scoreQuery:
    print(f'{s} ')

# output: 97 92 81
```

## Build and Run CPython
```bash
# Regeneration from Modified Grammar
cd cpython
make regen-pegen      # python.gram → Parser/parser.c + Parser/parser_invalid.c
make regen-keyword    # python.gram → Lib/keyword.py
make -j8              # then compile

# Rebuild
cd /Users/justinchung/Code/Python/PyLINQ/cpython
make -j8            # or: make OPT="-g -O0" -j8   for easier stepping

# Run the test once to refresh the .pyc
./python.exe -m unittest test.test_query.QueryMergeTests.test_merged

# Run cpython
./cpython/python.exe file.py
```

## Stage 1: Lexer (Tokenizer) + Parser (PEG)

### Requirements
Lexer: Key tokens: [`from`, `where`, `select`]. `Tokenizer` already produces soft keywords, so we can reuse the soft tokens for `where` and `select`. `from` is already a hard keyword but can be resolved to our use case based on grammatical context.

Parser: Integrate new context-free grammar (CFG) of our functionality, `query_expression`, to the existing parser, PEG. This allows us to reuse the well-established PEG expressions:

```
query_expression:
        'from' NAME 'in' expression
        "where" expression
        "select" expression
```

1. Parentheses are optional around the query.
2. `where` is optional.
3. More than one `from/where` clause is allowed.

### How to Verify
We're not building AST yet. To verify the implementation, give `query_expression` a temporary placeholder action, regenerate CPYthon's parser, and check that valid queries parse while invalid ones fail.