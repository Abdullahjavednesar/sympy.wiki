# Into

On this page I'd like to describe the process of implementing new
special functions. There should be a list of all point one usually has
to take care of. 

Warning: This information is still work in progress. Some
arguments may be incomplete or wrong.

# Getting started

The class `Function` is the base class for all functions. It is located in `sympy.core`.
First we start a new file with the name of the new function.
Then we import the base class with

```
from sympy.core.function import Function
```

Now we can subclass from it. The example is based on the Gaussian error function `erf(z)`.
We start a new python class with:

```
class erf(Function):
    """
    The Gauss error function.   
    """
```

I added a first small docstring. (See below for information
how a good docstring should look like.)

TODO:

* How to export the new function (add in `__init__`)
* Better to append in files where similar functions are
* Common baseclass for families of functions (trigonometric, bessel, ...)

# Basic properties

The new function `erf(z)` takes only one (complex) argument. We
tell sympy this with the following varibale assignment.

```
    nargs = 1  
```

This has to be done on the toplevel in the new class.
(On the same level where you usually put new `def ...:` statements.)

At this point we can go into a python shell and call the new function.

```
>>> z = Symbol("z")
>>> erf(z)
erf(z)
```

However there is not much more we can do with it yet.

The arguments (in this case `z`) are stored in the
member variable `self.args` which is always a list,
even if there is only one element in it.

We can always retrieve the argument `z` by `self.args[0]`
If the function would take two arguments `f(x,y)`
then we would use `self.args[0]` and `self.args[1]`
for getteing back `x` and `y`.

TODO:

* Are the args sorted? (Remebers me of a atan2 fix to finish)


# Function evaluation

## Special values

* Values at single point in `C`
* Values at (real) infinities `oo` and `-oo`

## Symmetries

* Even/odd functions
* Complex mirror symmetry

### Complex mirror symmetry

The definition is given by the following transformation rule:
$conjugate(f(x)) -> f(conjugate(x))$

This code snippet implements what is called "mirror symmetry":
```
    def _eval_conjugate(self):
        return self.func(self.args[0].conjugate())
```

# Differentiation

## Multiple arguments



# Series expansions


* Which methods to implement?


# Integration

* Enabling function in the integration routines.

* Extending the tables for the `meijerG` routines

* See sphinx doc:
  [Extending the Hypergeometric Tables]
  (http://docs.sympy.org/0.7.1/modules/simplify/hyperexpand.html#extending-the-hypergeometric-tables)

# Limit calculation

* Simple cases

* Extensions to allow a function to be tractable by the `Gruntz` algorithm
