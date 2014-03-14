These are the release notes for SymPy 0.7.6, which has not been released yet.

This version of SymPy has been tested on Python 2.6, 2.7, 3.2, 3.3, 3.4, and
PyPy.

## Major changes

## Backwards compatibility breaks and deprecations

## Minor changes

* Updated the parsing module to allow sympification of lambda statements to their SymPy equivalent.
* Lambdify now has a kwarg `use_array`, which will use numpy.array instead of numpy.matrix for matrices
