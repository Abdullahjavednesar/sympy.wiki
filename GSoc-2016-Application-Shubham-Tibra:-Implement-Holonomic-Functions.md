# About Me
## Name and Contact Information
**Name**: Shubham Tibra<br/>
**University**: [Indian Institute of Technology, Kharagpur](http://iitkgp.ac.in/)<br/>
**Major**: Mathematics and Computing<br/>
**email**: [shubh.tibra@gmail.com](mailto:shubh.tibra@gmail.com)<br/>
**Github Username**: [shubhamtibra](https://github.com/shubhamtibra)<br/>
**Time-zone**: UTC+5:30
## Personal and Programming Background
Hi, I am Shubham Tibra a second year undergraduate student at IIT Kharagpur, India. I'm pursuing a degree in Mathematics and Computing.

I work on Ubuntu 14.04 LTS with Sublime Text 3 as my primary text editor,I like it mainly because of it's user-friendly GUI and lot's of other cool features.

I'm proficient in C and Python. I started programming in C but then I got introduced to Python and have been using it since then. I like Python because it is an interpreted language which gives you freedom to do so much things dynamically. Prototyping anything in Python is very easy and requires less man-work than any other programming language. You can focus more on programming and need not to worry about things like pointer and stuff.

I know how to use Git and Github quite well. If I am ever stuck, I go to Google and always come back with a solution.
## Contributions to Sympy
I started contributing to Sympy in late January 2016 by solving Easy-to-Fix bugs and here is a list of all the merged and unmerged contributions so far in chronological order:

(Merged) `sinc added to the meijerg tables` [#10480](https://github.com/sympy/sympy/pull/10480)

(Merged) `Improper integral does not evaluate #10445` [#10515](https://github.com/sympy/sympy/pull/10515)

(Merged) `integrate((sign(x - 1) - sign(x - 2))*cos(x), x) raises TypeError #7163` [#10530](https://github.com/sympy/sympy/pull/10530)

(Merged) `solveset(domain=S.Reals) rewrites the function in the answer. #10425` [#10549](https://github.com/sympy/sympy/pull/10549)

(Unmerged) `dsolve() converts floats to integers/rationals #10379` [#10562](https://github.com/sympy/sympy/pull/10562)

(Merged) `dsolve() converts floats to integers/rationals #10379` [#10619](https://github.com/sympy/sympy/pull/10619)
# Theory and Motivation
A function is called holonomic if it satisfies a linear homogeneous ODE with polynomial coefficients. Technically, we can say that there must exist polynomials p0, p1, .... pr such that:

    p0(x)f(x) + p1(x)f'(x) + p2(x)f''(x) + · · · + pr(x)f'''..r times(x) = 0

These functions are generalization of hypergeometric functions and represents all algebraic, rational, polynomial and hypergeometric functions. (In Discrete case, a sequence is holonomic if it satisfies a linear homogeneous recurrence relation with polynomial coefficients.)

Examples of Holonomic Functions:

* exp(x): f'(x) − f(x) = 0

* log(1 − x): (x − 1)f''(x) − f'(x) = 0

* Fibonacci numbers, Factorial, Binomial Coefficients(Discrete Case)

* Bessel functions, Hankel functions, Struve functions, Airy functions, Polylogarithms, Elliptic integrals, the Error function, Kelvin functions, Mathieu functions etc..

Not all basic functions we know are holonomic e.g. tan(x), sec(x), Riemann Zeta function etc. are not holonomic.

Holonomic functions are closed under addition, multiplication, differentiation, integration, application of a holonomic function to an algebraic function. i.e. applying these operations on holonomic functions then the resulting function is also holonomic.

The function is uniquely defined by the differential equation it satisfies and a set of initial conditions. Thus, the function can be easily represented by a matrix for coefficients of the polynomial in the differential equation and a vector of initial conditions.

The fact that these functions cover a lot of usual mathematical functions we generally encounter and they have algorithmic closure properties (i.e. given annihilating operators of two holonomic functions f and g, an annihilating operator of a function h obtained defined by different operations can be determined using different algorithms.) and the easiness of representing them on a computer, makes them a powerful tool in computer algebra. As we know that the product of two hypergeometric functions is not generally hypergeometric, converting a Sympy expression into hypergeometric is not possible every time, but to holonomic is much more feasible as they can also be multiplied.
# The Project and Implementation
TODO





