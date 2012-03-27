Discussed here https://groups.google.com/forum/#!msg/sympy/yLHpxsguI0M/4Ng4VhYYah8J

# Features

An example with scalar fields over a trivial manifold:
```
# There is some implicit manifold behind all this.
# In the final code this will be explicit.

# define coordinate systems
R2 = RectangularCoordinateSystem(dim=2)
P2 = PolarCoordinateSystem(dim=2)

# from abstract point to coordinate representation and back
R2_chi = R2.to_coords # take a Point instance and return a column vector
R2_chi_inverse = R2.to_point # take a column vector and return a Point
P2_chi = P2.to_coords
P2_chi_inverse = P2.to_point

print P2_chi(R2_chi_inverse(Matrix([x, y])))
> [ sqrt(x**2 + y**2) ]
> [ atan(y,x)         ]

# define a point
point1 = R2_chi_inverse(Matrix[x, y])
point2 = P2_chi_inverse(Matrix[rho, theta])


# define a scalar function over the manifold
f_in_polar = a_SYMPY_function_that_takes_two_arguments
f = ManifoldFunction(f_in_polar, P2_chi)

print f(point1)
> x**2 + y**2
print f(point2)
> rho

# also some functions are already defined as methods of the coordinate system
print R2.x(point2)
> rho*sin(theta)
```

### List of Features (i.e. rules to implement):
  - defining a manifold with arbitrary (in form and number) coordinates systems
  - scalar fields
  - vector fields
    - basis fields
    - directional derivatives of scalar fields
      - including the special cases of div, rot, laplacian, ...
    - integral curves
      - differential equation for specified coordinates
      - Taylor expansion independent of coordinates
      - evolution operator
    - commutators (of vectors/directional derivatives)
  - one-form fields
    - basis fields and dual fields
    - differentials of scalar functions
  - higher rank forms
    - zero order form
    - tensor product of higher rank forms
    - wedge product
      - of one-forms and then of higher rank forms
    - 

### Implementation Style:
Most of the objects will derive from `Symbol` of `Function`. The manifolds and spaces will derive from `Basic` or even `object`. `Mul` and `Add` will be used (no subclassing of Expr) in some way akin to `evaluate=False`. `.flatten` will be used for the scalar part of the expressions because it is the closest thing to a canonicalizer that we have, but the rest will be canonicalized by some global function (`vector_canonicalizer` for example). At the end of the project this will be moved inside `__mul__` and `__add__` (ugly solution but to me it seems that it is the best before having some kind of AST crawlers, this was discussed on the mailing list). The rest is just implementing straightforward mathematical rules.

