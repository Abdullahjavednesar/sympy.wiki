# Release notes for SymPy 0.7.4

These are the release notes for SymPy 0.7.5, which has not been released yet.

This version of SymPy has been tested on Python 2.6, 2.7, 3.2, 3.3, and
PyPy.

## Major changes

## Backwards compatibility breaks and deprecations

- Removed deprecated Real class and is_Real property of Basic, see [issue 1721](http://code.google.com/p/sympy/issues/detail?id=1721).
- Removed deprecated 'each_char' option for symbols(), see [issue 1919](http://code.google.com/p/sympy/issues/detail?id=1919).
- The `viewer="StringIO"` option to `preview()` has been deprecated. Use
  `viewer="BytesIO"` instead. See [issue 3984](https://code.google.com/p/sympy/issues/detail?id=3984).
- `TransformationSet` has been renamed to `ImageSet`.  Added public facing `imageset` function.
