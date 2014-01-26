These are the release notes for SymPy 0.7.5, which has not been released yet.

This version of SymPy has been tested on Python 2.6, 2.7, 3.2, 3.3, and
PyPy.

## Major changes

* New routines for efficiently compute the _dispersion_ of a polynomial
  or a pair thereof.

* fancy indexing of matrices is now provided, e.g. `A[:, [1, 2, 5]]` selects all rows and only 3 columns.

* enumeration of multisets has been greatly enhanced (see new file sympy.utilities.enumerative.py)

* `distance` methods were added to Line and Ray to compute the shortest distance to them from a point.

* the `normal_lines` method was added to Ellipse to compute the lines from a point that strike the Ellipse
at a normal angle.

* `inv_quick` and `det_quick` were added as functions in solvers.py to fascilitate fast solution of
small symbolic matrices; their use in solve has reduced greatly the time needed to solve such systems.

* `solve_univariate_inequality` has been added to sympy.solvers.inequalities.py.

## Minor changes

* Some improvements of the gamma function.

* `generate_bell` now generates correct permutations for any number of elements.

* It is no longer necessary to provide nargs to objects subclassed from Function unless
an eval method is not defined. (If eval is defined, the number of arguments will be
inferred from its arguments.)

* geometric Point creation will be faster since simplification is done only on Floats

* solutions from solve of equations involving multiple log terms are more robust

* idiff can now return higher order derivatives

## Backwards compatibility breaks and deprecations

* the `submatrix` method of matrices was removed; access the functionality
by providing slices or list of rows/columns to matrix directly, e.g. `A[:, [1, 2]]`

* Matrix([]) and Matrix([[]]) now both return a 0x0 matrix

* `terms_gcd` no longer removes a -1.0 from expressions

* `extract_multiplicatively` will not remove a negative Number from a positive one, so
`(4*x*y).extract_multiplicatively(-2*x)` will return None.

* the shape of the result from `M.cross(B)` now has the same shape as matrix M.

* input to a function created by lambdify no longer needs to be flattened if it involves iterables

* factorial of negative numbers is no longer 0
