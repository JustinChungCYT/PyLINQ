# Stage 2: AST
Design: lower each query directly to a GeneratorExp.
Query expression returns lazy Iterables, so it should be compatible with all Python functions that accepts Iterable (e.g. min(), max(), sum(), list(), tuple(), any(), and all()).
Note: if we lower directly to Python's GeneratorExp, we're producing a generator iterator, not merely an abstract re-iterable sequence. Generator expressions are lazy, but once consumed they're exhausted. Thus, with a generator-based implementation the execution would print results during the first loop only. We will keep it this way for now though as our focus is adding new Python syntax.

```python
class Student:
    def __init__(self, name, score, major):
        self.name = name
        self.score = score
        self.major = major

s1 = Student('A', 100, 'M1')
s2 = Student('B', 90, 'M2')
s3 = Student('C', 60, 'M1')
s4 = Student('D', 79, 'M1')
s5 = Student('E', 95, 'M3')

# data source
students = [s1, s2, s3, s4, s5]
```

1. Simple happy path:
```python
# define query expression; returns lazy Iterable
studentsQuery = 
    from s in students
    where s.score > 80
    select s

# execute query; consumes Iterable
for student in studentsQuery:
    print(student.score)

# output: 100, 90, 95
```

2. Multiple `where` clauses:
```python
# two where clauses
studentsQuery1 =            \
    from s in students      \
    where s.score > 80      \
    where s.major == 'M1'   \
    select s

# one where clause, two predicates
studentQuery2 = (
    from s in students
    where s.score > 80 and s.major == 'M1'
    select s
)

for student in studentsQuery1:
    print(student.name)
for student in studentsQuery2:
    print(student.name)
    
# both print 'A'
```

3. Nested Queries
```python
# Added data source
class Award:
    def __init__(self, title, requirement, major):
        self.title = title
        self.requirement = requirement
        self.major = major

a1 = Award('A1', 90, 'M1')
a2 = Award('A2', 85, 'M1')
awards = [a1, a2]

# select the students who major in M1 whose score is higher than the major average
studentsQuery = (
    from s in students
    where s.major == 'M1'
    where s.score > min(
        from a in awards
        where a.major == 'M1'
        select a.requirement
    )
    select s
)

for student in studentsQuery:
    print(student.name)
# output: ['A']
```

## Regeneration from Modified Grammar
```bash
cd cpython
make regen-pegen      # python.gram → Parser/parser.c + Parser/parser_invalid.c
make regen-keyword    # python.gram → Lib/keyword.py
make -j8              # then compile
```

## Comparison with MS LINQ (List support only)
### Matches
1. Any number of `where` clauses in a `from` clause
2. Deferred execution
3. Both iterate the list itself and not a copy
4. Nesting