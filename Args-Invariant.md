This is based off of https://github.com/sympy/sympy/pull/2095#issuecomment-17747753

What should the invariant for SymPy functions regarding `args` be?  The basic invariant is `expr == expr.func(*expr.args)`.  However, there are some questions about leaf nodes.

Basically, it boils down to, what is a leaf?

1. A non-Basic
2. An instance of Atom
3. A Basic with empty .args

I used to say 2, but I now think that it is wrong. Atom is a convenient core class, but there is really no reason to use it instead of 3. At any rate, Atom is definitely a special case of 3. But requiring every class with empty args to be an Atom would be difficult, lead to unexpected corner cases, and wouldn't even make sense (a good example here is `Tuple()`, the empty Tuple).

Now, here would be the exact invariants in each case

1. `expr == expr.func(*args)`
3. `expr.args == () or expr == expr.func(*expr.args)`

Additionally, each instance of Basic would also satisfy

3. All elements of `expr.args` are instances of Basic. In code, `all(isinstance(arg, Basic) for arg in expr.args)`.

Some examples of where this comes up (all leaf objects, or near leaf objects if we choose 1)

- Symbol
- Integer
- Rational
- NumberSymbol
- MatrixSymbol (has a string name, and two integer shape arguments)

*TODO: Does anyone want to format this into a table?*

### Pros of 1 over 3/Cons of 3 over 1
- Easier to conceptualize, in the sense that all parts of an expression that define that expression are in .args
- Easier to write objects. You don't have to write custom `__eq__` or `_hashable_content` if you want to make non-Basic objects part of the object.
- Objects like `MatrixSymbol` might have part non-Basic and part Basic args, but 3 would require all or nothing (or a #2093 type workaround that uses a nesting the intuitive feeling of the object).
- The invariant looks simpler.
- non-Basics are treated as part of the expression tree. Any expression tree manipulation will also affect them.

### Cons of 1 over 3/Pros of 3 over 1
- People might take it too far. If there is a Basic version of an object, you really should be using that object (e.g., use `Integer(1)` instead of `1` or `Tuple` instead of `tuple`). Otherwise you miss the whole point of having those objects in the first place.
- Code that walks expression trees always has to be special-cased to look out for non-Basics.
- It's a nice assumption to make (all elements of `.args` are Basic). It means you can write `for arg in expr.args` and know that you can call any method of Basic on `arg`.
- Existing code assumes this.
- Treating non-Basics as part of the expression tree can be confusing. For example, `Symbol('x').xreplace('x', 'y')` will return `Symbol('y')`, but not because it replaced `'x'` with `'y'`, but because `'x'` is sympified into `Symbol('x')` and `'y'` is sympified into `Symbol('y')` and those are replaced (and there is nothing special about the non-Basic `str` in this case).  Doing 1 consistently would require changing the whole way that sympification is handled throughout SymPy.
- With 1, there can be non-leaf nodes without any leaves, because there will
  still be objects with empty args (`Tuple()` is again a classic example).  In
  some sense, these objects will *still* have to be leaves, so perhaps 1
  should really be `obj.args == () or not isinstance(obj, Basic)`.  However,
  to be sure, the invariant does not need to include this because if `obj.args
  == ()`, then it must be the case that `obj == obj.func()`.

## Algorithms

But I think an important thing to consider is what expression traversal functions would look like with each of the invariants.

To be fair, there is a difference between 1 algorithms and 3 algorithms, in that the 1 algorithms treat the non-Basics

### preorder_traversal

Note: to make these generators in their current form, you need Python 3.3's `yield from`.  However, as we see below, the usual use case of the pre-order traversal is to use it to actually recurse through an expression, rebuilding at some part, and returning the result.   Thus, for simplicity, this version just prints each node.

1.

```py
def preorder_traversal(expr):
    print expr
    if isinstance(expr, Basic):
        for arg in expr.args:
            preorder_traversal(arg)
```

3.

```py
def preorder_traversal(expr):
    print expr
    for arg in expr.args:
        preorder_traversal(arg)
```

### exact replacement

1.

```py
def xreplace(expr, old, new):
    if expr == old:
        return new
    if isinstance(expr, Basic):
        return expr.func(*[xreplace(arg, old, new) for arg in expr.args])
    return expr
```

3.
```py
def xreplace(expr, old, new):
    if expr == old:
        return new
    if expr.args:
        return expr.func(*[xreplace(arg, old, new) for arg in expr.args])
    return expr
```

### Atoms

1.

```py
def atoms(expr, classes):
    ret = set()
    if isinstance(expr, classes):
        ret |= set([expr])
    if isinstance(expr, Basic):
        for arg in expr.args:
            ret |= atoms(arg, classes)
    return ret
```

3.

```py
def atoms(expr, classes):
    ret = set()
    if isinstance(expr, classes):
        ret |= set([expr])
    for arg in expr.args:
        ret |= atoms(arg, classes)
    return ret
```
