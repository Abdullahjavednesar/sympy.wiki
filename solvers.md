Solvers
========

## Univariate Equation without symbolic coefficients

### Polynomials

Any univariate polynomial upto degree four can be solved by sympy.
It is known that there can be no general formula for solving fifth or higher
order polynomials in terms of their radical but nevertheless many special type
of higher order polynomials that can be solved by sympy.
Methods to solve solvable quintics are implemented in sympy. Methods to solve
solvable sixtic and septic polynomials can be added in future.

`sympy.poly.polyroots` holds the code to solve polynomials.


### Pure hyperbolic or Pure trigonometric Equations

They are basically solved by converting the expression into polynomials with
suitable generator. Hyperbolics are rewritten in terms of exponentials and
trigonometric functions are written in terms of tan. Then if the expression is
a rational expression in tan with a single generator, it is solved as an univariate 
rational.
If it isn't then it is converted to exponential with imaginary powers.

For example:

`cos(x) + sin(x)` gets converted to `(-tan(x/2)**2 + 1)/(tan(x/2)**2 + 1) + 2*tan(x/2)/(tan(x/2)**2 + 1)`
This expression has `-tan(x/2)**2 + 2*tan(x/2) + 1` as it's numerator which has a solution as `tan(x/2) = 1 +- sqrt(2)`. From it value of `x` can be calculated as `-pi/4` and `3*pi/4`

But for `tan(x) + tan(x/2)` sympy sees it as a polynomial with two generators
that is `tan(x)` and `tan(x/2)`, then it is further converts the expression
to rational function of exponentials with imaginary powers.

#### Possible improvement in solving Pure trig equations

It is a great idea to convert the trigonometric expression to rational in `tan`, but
further converting them to `f(e**(I*x))` form can be avoided. For example sympy
cannot solve `sin(3*x) + sin(6*x)` though it can solve `sin(x) + sin(2*x)`.
A possible reason is that the degree of the converted `f(exp(a*I*x))` expression gets too
big to handle efficiently.

Any rational function `f` with only trigonometric functions a generators can be
converted to another rational function `g` with generators as `tan(a_1*x)`,
`tan(a_2*x)`, `tan(a_3*x)`, ... then `g` can be further converted to a rational
function `h` with a single generator `tan(a*x)` where `a` is the greatest
common divisor of `a_1, a_2, a_3, ...`. This can be solved using polynomial
solving techniques. The method can be easily isolated to a single function 
`_solve_trig` or `_trig_solve`.

### Transcendental equations

### Piecewise equations

## Univariate Equations with symbolic coefficients

## Univariate System of Equations

## Multivariate Equations

## Multivariate System of Equations

## checksol

## Relational expressions
