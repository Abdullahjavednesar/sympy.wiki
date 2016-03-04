# About Me
## Name and Contact Information
**Name**: Shubham Tibra<br/>
**University**: [Indian Institute of Technology, Kharagpur](http://iitkgp.ac.in/)<br/>
**Major**: Mathematics and Computing<br/>
**email**: [shubh.tibra@gmail.com](mailto:shubh.tibra@gmail.com)<br/>
**Github Username**: [shubhamtibra](https://github.com/shubhamtibra)<br/>
**Time-zone**: UTC+5:30
## Personal Background
Hi, I am Shubham Tibra a second year undergraduate student at IIT Kharagpur, India. I'm pursuing a degree in Mathematics and Computing.<br/><br/>
I work on Ubuntu 14.04 LTS with Sublime Text 3 as my primary text editor,I like it mainly because of it's user-friendly GUI and lot's of other cool features.<br/><br/>
I'm proficient in C and Python. I started programming in C but then I got introduced to Python and have been using it since then. I like Python because it is an interpreted language which gives you freedom to do so much things dynamically. Prototyping anything in Python is very easy and requires less man-work than any other programming language. You can focus more on programming and need not to worry about things like pointer and stuff.<br/><br/>
I know how to use Git and Github quite well. If I am ever stuck, I go to Google and always come back with a solution.
## Contributions to Sympy
I started contributing to Sympy in late January 2016 by solving Easy-to-Fix bugs and here is a list of all the merged and unmerged contributions so far in chronological order:

(Merged) `sinc added to the meijerg tables` [#10480](https://github.com/sympy/sympy/pull/10480)

(Merged) `Improper integral does not evaluate #10445` [#10515](https://github.com/sympy/sympy/pull/10515)

(Merged) `integrate((sign(x - 1) - sign(x - 2))*cos(x), x) raises TypeError #7163` [#10530](https://github.com/sympy/sympy/pull/10530)

(Merged) `solveset(domain=S.Reals) rewrites the function in the answer. #10425` [#10549](https://github.com/sympy/sympy/pull/10549)

(Unmerged) `dsolve() converts floats to integers/rationals #10379` [#10562](https://github.com/sympy/sympy/pull/10562)

(Merged) `dsolve() converts floats to integers/rationals #10379` [#10619](https://github.com/sympy/sympy/pull/10619)
# The Project
## Abstract
A Holonomic function satisfies a linear homogeneous ODE with polynomial coefficients. These functions are generalization of hypergeometric functions and represents all algebraic, rational, polynomial and hypergeometric functions. (Discrete cases satisfies a linear homogeneous recurrence relation with polynomial coefficients.)
Examples of Holonomic Functions:
* exp(x): f'(x) − f(x) = 0
* log(1 − x): (x − 1)f''(x) − f'(x) = 0
* Fibonacci numbers, Factorial, Binomial Coefficients 
* Bessel functions, Hankel functions, Struve functions, Airy functions, Polylogarithms, Elliptic integrals, the Error function, Kelvin functions, Mathieu functions, . . .

The function is uniquely defined by the differential equation it satisfies and a set of initial conditions. Thus, the function can be easily represented by a matrix for coefficients of the polynomial in the diff. eq.(or we can call it Ore polynomial in terms of Ore Algebra) and a vector of initial conditions. Holonomic functions are closed under addition, multiplication, differentiation, integration, application of a holonomic function to an algebraic function.

These closure properties are algorithmic, and thus given annihilating operators of holonomic functions f and g, an annihilating operator of a function h obtained by above mentioned operations can be determined by different algorithms.

As we have the differential equation and initial conditions, numerical value can be obtained using any numerical method upto required numerical precision.

