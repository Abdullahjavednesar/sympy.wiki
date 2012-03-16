Discussed here https://groups.google.com/forum/#!msg/sympy/yLHpxsguI0M/4Ng4VhYYah8J

```
# functions of multiple arguments in sympy
# should take both 
```

```
# define coordinate systems
R2 = RectangularCoordinateSystem(dim=2)
P2 = PolarCoordinateSystem(dim=2)

# from point to representation and from representation to point
R2_chi = R2.to_coords
R2_chi_inverse = R2.to_point
P2_chi = P2.to_coords
P2_chi_inverse = P2.to_point

print P2_chi(R2_chi_inverse(Matrix([x, y])))
> [ sqrt(x**2 + y**2) ]
> [ atan(y,x)         ]

# define a point
point1 = R2_chi_inverse(Matrix[x, y])
point2 = P2_chi_inverse(Matrix[rho, theta])


# define a scalar function over the manifold
## signature (maybe python can be smarter about that, maybe decorators can be used)
sig = Signature(2, 1) # from R**2 to R
#(or maybe it is better to precise the vector field directly)
# sig= Signature(the_manifold_on_which_I_work.vector_field, VectorField(field='R', dim=1))
# where the_manifold_on_which_I_work.vector_field is VectorField(field='R', dim=2)
f_in_polar = lambda m : m[0] # something that takes a matrix (rho, theta) and returns a scalar
f = AbstractFunction(sig, f_in_polar, P2_chi)

print f(point1)
> x**2 + y**2
print f(point2)
> rho

# also some functions defined as methods of the coordinate system
print R2.x(point2)
> rho*sin(theta)

# define a vector function over the manifold

```