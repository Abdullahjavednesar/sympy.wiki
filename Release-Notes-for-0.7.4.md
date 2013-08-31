# Release notes for SymPy 0.7.4

These are the release notes for SymPy 0.7.4, which has not been released yet.

This version of SymPy has been tested on Python 2.6, 2.7, 3.2, 3.3, and
PyPy.

## Major changes

### Geometric Algebra

The internal representation of a multivector has been changes to more fully
use the inherent capabilities of SymPy. A multivector is now represented by a
linear combination of real commutative SymPy expressions and a collection of
non-commutative SymPy symbols.  Each non-commutative symbol represents a base
in the geometric algebra of an N-dimensional vector space. The total number of
non-commutative bases is `2**N - 1` (`N` of which are a basis for the vector
space) which when including scalars give a dimension for the geometric algebra
of `2**N`.  The different products of geometric algebra are implemented as
functions that take pairs of bases symbols and return a multivector for each
pair of bases.

The LaTeX printing module for multivectors has been rewritten to simply extent
the existing sympy LaTeX printing module and the sympy LaTeX module is now
used to print the bases coefficients in the multivector representation instead
of writing an entire LaTeX printing module from scratch.

The main change in the geometric algebra module from the viewpoint of the user
is the inteface for the gradient operator and the implementation of vector
manifolds:

The gradient operator is now implemented as a special vector (the user can
name it `grad` if they wish) so the if `F` is a multivector field all the
operations of `grad` on `F` can be written `grad*F`, `F*grad`, `grad^F`,
`F^grad`, `grad|F`, `F|grad`, `grad<F`, `F<grad`, `grad>F`, and `F>grad` where
`**`, `^`, `|`, `<`, and `>` are the geometric product, outer product, inner
product, left contraction, and right contraction, respectively.

The vector manifold is defined as a parametric vector field in an embedding
vector space. For example a surface in a 3-dimensional space would be a vector
field as a function of two parameters. Then multivector fields can be defined
on the manifold. The operations available to be performed on these fields are
directional derivative, gradient, and projection. The weak point of the
current manifold representation is that all fields on the manifold are
represented in terms of the bases of the embedding vector space.

### Classical Cryptography

Implements:
- Affine ciphers
- Vigenere ciphers
- Bifid ciphers
- Hill ciphers
- RSA and "kid RSA"
- linear feedback shift registers.

### Other

- Arbitrary comparisons between expressions (like `x < y`) no longer have a
boolean truth value. This means code like `if x < y` or `sorted(exprs)` will
raise `TypeError` if `x < y` is symbolic.  A typical fix of the former is `if
(x < y) is True` (assuming the `if` block should be skipped if `x < y` is
symbolic), and of the latter is `sorted(exprs, key=default_sort_key)`, which
will order the expressions in an arbitrary, but consistent way, even across
platforms and Python versions.

## Backwards compatibility breaks and deprecations

- Removed deprecated Real class and is_Real property of Basic, see [issue 1721](http://code.google.com/p/sympy/issues/detail?id=1721).
- Removed deprecated 'each_char' option for symbols(), see [issue 1919](http://code.google.com/p/sympy/issues/detail?id=1919).
