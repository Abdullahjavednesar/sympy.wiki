#About me

##Contact Information

***Name*** : Shivam Vats  
***University*** : [Indian Institute of Technology, Kharagpur](http://www.iitkgp.ac.in/)  
***email-id*** : shivamvats.iitkgp@gmail.com  
***github username*** : [shivamhzb](https://github.com/shivamvats)

##Personal Information

My name is Shivam Vats, a second year undergraduate student at IIT Kharagpur, India. I am pursuing a degree in Mathematics and Computing. I use Ubuntu 14.04 LTS on my workstation and Vim (with some really cool extensions) as my primary text editor. I've been using Winpdb for debugging for some time now, and think it's really awesome. I've been coding in C and C++ for over 3 years and in Python for over a year and am proficient in all three of them now. 

I have a decent exposure to various topics in Maths, with courses taken including those in Linear Algebra, Computational Number Theory, Probability and Statistics, Discrete Mathematics, ODE and PDE. I am also familiar with real and complex analysis and abstract algebra.


#The Project  
##Motivation

###Series-expansion

Series expansion and series manipulation are of fundamental importance to dealing with most mathematical operations. In most practical situations, an exact solution is not possible and we need to find a sufficiently approximate solution. An immediate example is evaluating exp(x):    
`exp (x) = 1 + x/1! + x^2/2! + x^3/3! + x^4/4! ...`

We can get as close to the actual value as we want, by simply considering more terms of the expansion. Most advanced algorithms for computation of limits, including Grutz<sup>[4]</sup> (that Sympy uses), make heavy use of series expansion.

Further, applications are in solving differential equations, partial differential equations (**give example/expand), integration, and others.

The goal of CSymPy is to be have a speed comparable or better than other CAS, including Mathematica, Ginac and Maple. However, currently it lacks the ability to represent a series and compute the series expansion of a function. As already explained, for CSymPy to be able to compete with or replace other CAS, it has to have a robust and fast series module.

For many common functions like `exp(x)`, `sin(x)`, `log(1+x)`, we have a formula, which gives us as many terms of the series as we want. For example, the above exponential function can be written as:
**Formula for exp(x)**

Even though the final series is infinite, manipulations of such series is easy as we only need to deal with the formulas. However, such a closed form is not always possible. In such situations, when we have to manipulate two infinite series, we can deal with only a part of the series. So, depending on the accuracy we want, we operate on polynomials of some chosen degree `n`. For example:  
`p(x) = a0 + a1*x + a2*x**2 + ..... + an*x**n`

By doing so, we are effectively converting the problem to one of polynomial arithmetic. This brings us to a pre-requisite for series expansion- a Polynomial module.

###Polynomials

A polynomial is an expression consisting of variables (or indeterminates) and coefficients, where the variable can have only non-negative integer exponents. eg:  
`p(x) = x**2 + 2*x + 1`

A polynomial module is the backbone of any CAS. It finds application in solving equations, factorization, series expansion, mechanics, Physics, and so on. Sympy's current `poly` module is quite robust and extensive and hence should serve as a model for CSymPy too. However it suffers from two issues:

1. Polynomial representation is predominantly dense: A sparse representation will be faster and more efficient than a dense one, especially for multivariate polynomials. Even for polynomials of small degrees, sparse representation give comparable speed[5]. 
2. Lack of fast algorithms for polynomial multiplication: Kronecker's substitution trick give much faster performance. It packs the coefficients of the polynomial into a large enough integer. Then, polynomial multiplication is simply integer multiplication. After multiplying, the integer can be unpacked to get back the coefficients. Consider the problem of squaring `p = 34*x**3 + 56*x**2 + 78*x + 90`. The result is this polynomial: 
`1156*x**6 + 3808*x**5 + 8440*x**4 + 14856*x**3 + 16164*x**2 + 14040*x + 8100` 
Now take p evaluated at x= 10**5 and square this integer to get 1156038080844014856161641404008100. The coefficients can be easily read off from the integer (by modulo operation).
```
expr = (2*x + 1)**1000
R.dup_mul(expr, expr)   #Sympy's univariate multiplication, using Karatsuba
1.30838489532
R.kronecker_mul(expr, expr)   # Kronecker substitution
0.579982995987
```
See [Kronecker](https://github.com/shivamvats/sympy/commit/99b1fa5fecccb7a46b19d0863b4e8f3315f555da) for code.
The timings are with an unoptimised Kronecker substitution implementation, but does manage to show how 'slow' Sympy's current implementation is.

Hence, a combination of sparse representation and Kronecker substitution should give the faster possible result in CSymPy[6].

##The Plan

I plan to divide my project into three phases. At the end of each phase, we'll have something that can be merged into the code base. 

###I

I'll start by implementing a basic fast polynomial module in CSymPy. There are two ways to store polynomials:

* Dense representation: Storing an array of all the coefficients even if it is zero.
* Sparse representation: Storing the coefficients and powers in a dictionary or hashtable. eg. 3x^5y^2z^3+x as {(5, 2, 3): 3, (1, 0, 0):1}.

The polynomial module will have the following features/operations:
1. A class based extensible structure compatible with Sympy
2. Use of sparse representation
3. Fast basic operations including addition, subtraction, multiplication, division

####Implementation Details

There are two common ways implement sparse multivariate polynomials-
* The tuple representation using `std::vector` or `std::array` where we have a map in which the `vector`/`array` stores the powers of the variables and an `int` or `rational` stores the coefficient.
* Hashtable implementation using Kronecker substitution: We pack the exponents into one integer, e.g. if each requires 8 bits, then we need a total of 24 bits and we can use up to 64bit integers (or perhaps 128bit using the __int128 type in C++). So we pack them into one integer, and then use that integer as the key in the hashtable. So, multiplying two monomials means, the final key is got by adding the keys of the operands. For example, if we have a monomial `3x^5y^2z^3`, we can use 502030 as its key in the hashtable that maps (5,2,3) with (3).

There will be two layers of implementation:
* The interface layer: CSymPy uses [`Teuchos::RCP`](http://trilinos.org/docs/dev/packages/teuchos/doc/html/RefCountPtrBeginnersGuideSAND.pdf) smart pointer for reference counting. To make `Polynomials` work with Sympy, it needs to use `RCP` and hence will  be subclassed from `Basic`. Further, this will use `std::vector` to store the exponents. [I have implemented a prototype](https://github.com/sympy/csympy/pull/406). The prototype will form the visible layer of polynomials. However, it is currently slow due to overhead of `RCP`. To extend it to multivariate polynomials, it needs to use `std::vector`. However, `std::vector` allocates memory on the heap and is hence slow.  

A faster `vector` that will uses static allocation will solve this issue. See [Piranha's static vector](https://github.com/bluescarni/piranha/blob/master/src/static_vector.hpp) for reference.

* The fast layer: This layer will basically be a wrapper around a hashtable implemented using Kronecker  substitution. It will use a fast integer implementation that will smartly switch between machine `int` and `mpz`. Consequently, it will be much faster. [Implementation of smart integer class](https://github.com/certik/piranha/tree/intmpz).  
       
One possible issue with Kronecker substitution is that the exponents may be too large to be packed  in `__int64` or `__int128` or there might be an overflow due to operations. In those cases, an exception will be raised and the user will need to use the vector implementation.

###Implement Series class in Sympy
I plan to use [this](https://github.com/avichaldayal/sympy/commit/1ae792fb3ea4e73409cb4e389c232441aead344f) as a starting point. This needs to be modified to use sparse representation. 

I propose to create four classes- FormalBaseSeries, PowerSeries, LaurentSeries and PuiseuxSeries to represent base, power/taylor, laurent and puiseux series. Every series class will derive from FormalBaseSeries. The reason I favour creating different classes for different series is that user always knows what series to expect. Moreover new series  can easily be added by subclassing.

####FormalBaseSeries
To be updated

####PowerSeries
To be updated

####LaurentSeries
To be updated

####PuiseuxSeries
To be updated

However, there cannot be a very rigid division of series, so for example, if the user asks for the laurent series of `sin(x)`, he should get a LaurentSeries object even though, strictly speaking, it is a Taylor series. Further, results of arithmetic operations will also be of some Series class. So sum of two taylor series is a Taylor series, sum of a Taylor and laurent series is a laurent series, and so on.

I also propose to create a function, `series`, very much like the one in Sympy, that decides which series to evaluate and returns the appropriate series. However, the user can ask for evaluation of a particular type of series by specifying it. Further, the user should also have control over the way the series is returned.
```
series(exp(x), type=taylor)
***
```

There are two ways to return any expansion. We either return a specified number of terms or else we return a generator that can return the next term as many times as the user wants. The former is implemented in Sympy as nseries while the latter, called lazy expansion is implemented as lseries. Sympy's lseries is rather slow as by default, it internally uses nseries repeatedly.

One issue with nseries is that given a nested function, you never know how many terms you need to expand in the innermost function to finally get the desired order. There are two ways to tackle this:

1. Start with 'n' terms in the innermost part and if the order falls short, keep increasing 'n' till you get the desired order.
2. Start with 'n' terms in the innermost part and output whatever ordered expansion you get. This method would be much faster than the 1st one but there is no guarantee you'd get the requested order.

##Timeline

My summer vacation starts on 29th April and I can start coding right away.

###Community Bonding and Week 1 & 2
* Implement static vector
* Get the tuple-layer of polynomials ready for merge

### Week 3, 4 and 5 
* Finish fast integer implementation (if not yet ready)
* Modify the polynomial class to use fast integers and add functions
* Implement Kronecker substitution along with low-level polynomials.

### Week 6 and 7 
* Benchmark the fast poly and optimise it
* Send PR for series classes in Sympy
* Implement basic series functionality with tests in Sympy and get it merged 

### Week 8 
* Port the basic series structure to C++

### Week 10 and 11
* Add tests
* Implement additional functions

### Week 12 and 13
* Finish and pending tasks
* Benchmark the implementation against existing systems
* Buffer period

####References
1. http://www.cs.berkeley.edu/~fateman/papers/polysbyGMP.pdf
2. https://groups.google.com/forum/#!searchin/sympy/series/sympy/hiRuIHa8ImA/JLOBsMr9yUcJ  
3. http://link.springer.com/chapter/10.1007%2F978-3-319-02297-0_8#page-1: Contains definitions and algorithm for multiplication of DMP (Distributed Multivariate Polynomials)
4. http://www.cybertester.com/data/gruntz.pdf
5. https://mattpap.github.io/masters-thesis/html/src/conclusions.html#polynomial-arithmetics
6. https://groups.google.com/forum/#!topic/sympy/TVEp72mZ3Uo