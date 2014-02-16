These are the release notes for SymPy 0.7.5, which has not been released yet.

This version of SymPy has been tested on Python 2.6, 2.7, 3.2, 3.3, and
PyPy.

## Major changes

* New routines for efficiently compute the _dispersion_ of a polynomial
  or a pair thereof.

* Fancy indexing of matrices is now provided, e.g. `A[:, [1, 2, 5]]` selects all rows and only 3 columns.

* Enumeration of multiset partitions is now based on an implemenation of Algorithm 7.1.2.5M from
  Knuth's **The Art of Computer Programming**. 
  The new version is much faster, and includes fast methods for enumerating only those partitions 
  with a restricted range of sizes, and counting multiset partitions.
  (See new file sympy.utilities.enumerative.py.)

* `distance` methods were added to Line and Ray to compute the shortest distance to them from a point.

* The `normal_lines` method was added to Ellipse to compute the lines from a point that strike the Ellipse
at a normal angle.

* `inv_quick` and `det_quick` were added as functions in solvers.py to facilitate fast solution of
small symbolic matrices; their use in solve has reduced greatly the time needed to solve such systems.

* `solve_univariate_inequality` has been added to sympy.solvers.inequalities.py.

* `as_set` attribute for Relationals and Booleans has been added.

* Several classes and functions strictly associated with vector calculus were moved from `sympy.physics.mechanics` to a new package `sympy.physics.vector`. (PRs #2732 #2862)

* New implementation of the Ariy function `Ai` and `Bi` and their derivatives `Ai'` and `Bi'`. Most of the usual featurs of our special function are present. Notable exceptions are Gruntz limit computataion helpers and meijerG special functions integration code.
  

## Minor changes

* Some improvements of the gamma function.

* `generate_bell` now generates correct permutations for any number of elements.

* It is no longer necessary to provide nargs to objects subclassed from Function unless
an eval method is not defined. (If eval is defined, the number of arguments will be
inferred from its arguments.)

* geometric Point creation will be faster since simplification is done only on Floats

* solutions from solve of equations involving multiple log terms are more robust

* idiff can now return higher order derivatives

* Added `to_matrix()` method to `sympy.physics.vector.Vector` and `sympy.physics.dyadic.Dyadic`. (PR #2686).

* Printing improvements for sympy.physics.vector objects and mechanics printing. (PRs #2687, #2728, #2772, #2862, #2894)

* Functions with LaTeX symbols now print correct LaTeX. (PR #2772)

* init_printing now has a flag to prevent sympy printing of basic Python types. (PR #2683)

* improvements in evaluation of `imageset` for Intervals.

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
