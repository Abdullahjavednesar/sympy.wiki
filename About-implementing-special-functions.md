# Into

On this page I'd like to describe the process of implementing new
special functions. There should be a list of all point one usually has
to take care of.


# Function evaluation

## Special values

* Values at single point in `C`
* Values at infinities real `oo` and `-oo`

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
