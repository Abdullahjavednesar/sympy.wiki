#About me

##Contact Information

***Name*** : Shivam Vats  
***University*** : Indian Institute of Technology, Kharagpur  
***email-id*** : shivamvats.iitkgp@gmail.com  
***github username*** : shivamvats   

##Personal Information
My name is Shivam Vats, a second year undergraduate student at IIT Kharagpur, India. I am pursuing a degree in Mathematics and Computing. I use Ubuntu 14.04 LTS on my workstation and Vim (with some really cool extensions) as my primary text editor. I've been using Winpdb for debugging for some time now, and think it's really awesome. I've been coding in C and C++ for over 3 years and in Python for over a year and am proficient in all three of them now. 

I have had a fairly decent exposure to various topics in Maths, with courses taken including those in Linear Algebra, Computational Number Theory, Probability and Statistics, Discrete Mathematics, ODE and PDE besides familiarity with real and complex analysis and abstract algebra.


#The Project  
##Motivation
Currently CSympy lacks the ability to represent a series and compute the series expansion of a function. Series expansion and series manipulation is of fundamental importance in dealing with many mathematical operations like, integration, solving differential equations, function approximation, etc.

Though a closed form for any series is always helpful for manipulations, in many cases it is not possible. In such situations we usually do series manipulations with only a part of the series (say till powers of `n`). Thus, effectively we get polynomials to deal with. It is for this reason, that a decent polynomial arithmetic capability is a prerequisite for series expansion.  

##The Plan
The first thing to do would be to get polynomials working as soon as possible, as series expansion (even if tested on Sympy) would not be possible without it.

Hence, I'd need to first work on polynomials. I plan to divide my project into three phases. At the end of each phase, we'll have something that can be merged into the code base. 
* Extend polynomial capabilities by implementing sparse Kronecker substitution.  
* Using sparse representation, implement Series class in Sympy  
* Port it to C++  
Depending on how much time is left, I also wish to write Python wrappers for polynomials and series expansion.  

###Extending polynomial capabilities
CSymPy's polynomials must be fast and should be compatible with Sympy. Polynomials can be represented in two ways- 

* Dense representation: Storing an array of all the coefficients even if it is zero.
* Sparse representation: Storing the coefficients and powers in a dictionary or hashtable. eg. 3x^5y^2z^3+x as {(5, 2, 3): 3, (1, 0, 0):1}.

The sparse representation easily outperforms the dense one for large powers and performs well even for short/dense polynomials. Hence, I propose to implement a fast sparse polynomial module.

####Implementation Details
There are two common ways implement sparse polynomials-
* The tuple representation using `std::vector` or `std::array`.
* Hashtable implementation using Kronecker substitution: We pack the exponents into one integer, e.g. if each requires 8 bits, then we need a total of 24 bits and we can use up to 64bit integers (or perhaps 128bit using the __int128 type in C++). So we pack them into one integer, and then use that integer as the key in the hashtable.

There will be two layers of implementation:
* The interface or slow layer: To make `Polynomials` work with Sympy, it needs to use `RCP` and hence will  be subclassed from `Basic`. Further, this will use `std::vector`. A prototype is implemented [here]  (https://github.com/sympy/csympy/pull/406). This layer will be considerably slow due to overhead of `RCP` and because `std::vector` uses heap allocation. Thus, I'll implement a faster `vector` that will use static allocation. See [this](https://github.com/bluescarni/piranha/blob/master/src/static_vector.hpp) for reference.

* The fast layer: This layer will basically be a wrapper around a hashtable implemented using Kronecker  substitution. It will use a fast integer implementation that will smartly switch between machine `int` and `mpz`. Consequently, it will be much faster. [See](https://github.com/certik/piranha/tree/intmpz).  
       
One possible issue with Kronecker substitution is that the exponents may be too large to be packed  in `__int64` or `__int128`. In those cases, an exception will be raised and the user will need to use the slower tuple/vector implementation.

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