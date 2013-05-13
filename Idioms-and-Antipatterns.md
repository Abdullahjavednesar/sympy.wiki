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
- TODO: How to properly subclass Basic and Expr (and when to).

## Antipatterns

- When using `Wild`, be sure to use the `exclude` keyword to make the pattern
  deterministic.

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

- Don't use strings as input to functions. Rather, create the objects
  symbolically using Symbols and the appropriate SymPy functions, and
  manipulate them.

  **Don't**

  ```py
  >>> simplify("(x**2 + x)/x")
  x + 1
  ```

  **Do**

  ```py
  >>> x = Symbol('x')
  >>> simplify((x**2 + x)/x)
  x + 1
  ```

  **Reason**

  Support for string input is in many ways accidental. It only happens because
  functions call `sympify()` on their input to ensure that it is a SymPy object,
  and `sympify()` translates strings. Support for this may go away in a future
  version.

  There are many disadvantages to using strings:

  - They are not explicit. They make code much harder to read.

  - `sympify()` automatically turns all undefined names into Symbols of
    Functions, so if you have a typo, the string will still parse correctly, but
    the output will not be what you expect. For example

    ```py
    >>> expand_trig("sine(x + y)")
    sine(x + y)
    ```

    ```
    >>> expand_trig(sine(x + y))
    Traceback (most recent call last):
      File "<ipython-input-41-a8617eceeca5>", line 1, in <module>
        expand_trig(sine(x + y))
    NameError: name 'sine' is not defined
    >>> expand_trig(sin(x + y))
    sin(x)*cos(y) + sin(y)*cos(x)
    ```

    In the first example, `sine`, a typo for `sin` is parsed into
    `Function("sine")`, and it appears that `expand_trig` cannot handle it. In
    the second case, we immediately get an error from the undefined name `sine`,
    and fixing our typo, we see that `expand_trig` can indeed do what we want.

  - If you use strings, syntax errors won't be caught until the line is run. If you build
    up the expressions, syntax errors will be caught when Python compiles the
    script before any of it runs.

  - In code editors that do syntax highlighting, strings will be highlighted all
    one color, whereas Python expressions will be highlighted according to their
    actual content.

  - As mentioned, they are not officially supported or tested, and so may go
    away at any time.
