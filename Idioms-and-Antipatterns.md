# Idioms and Antipatterns

Here is a list of idioms and antipatterns in SymPy. You should use the former,
and avoid the latter.

Please edit this page with any idioms or antipatterns that you know of. Don't
worry about organization too much.

For most antipatterns, try to add an example of how it should be done instead.

## Idioms

- Rebuild an expression using `expr.func(*expr.args)`.
- When creating custom subclasses of `Basic` or `Expr`, make sure that it
  satisfies `expr == expr.func(*expr.args)`. Many very basic functions in
  SymPy rely on this idiom to modify an expression and rebuild it, such as
  `subs`.

## Antipatterns

- When using `Wild`, be sure to use the `exclude` keyword to make the pattern
  deterministic

**Don't**

```py
x, y = Symbols("x y")
a, b = Wild('a'), Wild('b')
(2*x + 3*y).match(a*x + b*y)
```

**Do**

```py
x, y = Symbols("x y")
a, b = Wild('a', exclude=[x, y]), Wild('b', exclude=[x, y])
(2*x + 3*y).match(a*x + b*y)
```

**Reason**

Without the exclude pattern, you may get matches that are technically correct,
but not what you wanted. This is especially likely if the expression you are
matching doesn't actually match your pattern. For example, using the above
without `exclude`:

```py
>>> (2 + 3*y).match(a*x + b*y)
{a: 2/x, b: 3}
```

This is technically correct, because `(2/x)*x + 3*y == 2 + 3*y`, but you
probably wanted it to not match at all. The issue is that you really didn't
want `a` and `b` to include `x` and `y`, and the `exclude` parameter lets you
specify exactly this. With the `exclude` parameter, the above match gives
`None`, meaning it did not match.
