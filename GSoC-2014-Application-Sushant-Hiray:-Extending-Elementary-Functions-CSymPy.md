## Personal Details

Name: Sushant Hiray

University: Indian Institute of Technology, Bombay

Email: hiraysushant@gmail.com 

Github/IRC: sushant-hiray

## Bio

I am a third year undergraduate pursuing B.Tech. in Computer Science and Engineering at Indian Institute of Technology, Bombay. I have covered a wide range of subjects ranging from Data Structures and Algorithms, Object oriented programming, Operating systems, Computer Architecture. 


## Contributions to CSympy
I've started working on CSympy quite recently and have helped fix a couple of small issues:

1. Fixed a printing issue of symbols such as -1x by changing it to 
 PR 119: Merged https://github.com/certik/csympy/pull/119

2. A minor fixing of links in documentation
 PR 120: Open https://github.com/certik/csympy/pull/120 
 
3. Working on Implementing DSW to check its performance wrt unordered_map in current implementation
 

## Project

### Project Abstract

Currently there are very few functions implemented in CSympy[15]. I aim to extend the module of the elementary functions further, on the similar lines of Sympy and GMP.
Expected Modules to be developed: Mirroring the Combinatorial module of SymPy and the Number Theory module of gmp library.
The numbers.py in combinatorial module of SymPy contain a lot of special numbers. I would look into completing a basic list first and then moving over to the other remaining numbers. More about this in the implementation details.

### Why this Project?
I've always had a keen interest in Number Theory since my High School. I was selected for the National Rounds of Maths Olympiad for 3 straight years. After joining University, to pursue my interests further I took a course of Discrete Mathematics, which basically involved playing around in Number Theory. I took interest in Sympy with the Number Theory module and I guess the primary reason of being drawn to CSymPy has been this. CSymPy is a particularly young project with lots of possibilities to add code, experiment over the performance of the algorithms and reiterate.  
Also having a fast algorithm implemented in C++ might prove to improve speed of calculating values for special numbers in large range. So, hopefully it would help improve the performance of SymPy.

### Project Details
The project aims at developing the `ntheory` module for CSymPy. Currently the `ntheory` implements the following functions[12]: 

* Basic: LCM,GCD, mod inverse and divides;
* Factorization: primefactors, primefactor multiplicities.
* Prime Functions: probablistic primality check, next prime.

Currently we are using GMP's number theorotical implementation. Only few of those have been implemented in the CSymPy version. We can look into implementing the remaining of the other functions, namely:

* Jacobi Symbol [1]
* Legendre Symbol [2]
* Fibonacci Number [3][7]
* Lucas Number [4][8]
* Binomial Coefficient of n over k [5][6]
* Factorial [9][10][14]

Of these, the Fibonacci Number is implemented a part of `combinatorial.numbers` module of SymPy and factorials as well as binomial are implemented in `combinatorial.factorials` module of functions in SymPy[11]. The functions implemented in factorials module are:

* Factorial*
* SubFactorial
* Rising Factorial[13]
* Falling Factorial
* Factorial2*
* Multifactorial*
* Binomial Coefficient*

The numbers implemented in numbers module of SymPy are:

* Fibonacci*
* Lucas*
* Bernoulli
* Catalan
* Bell
* Harmonic
* Euler
* Stirling 1st and 2nd Kind

Note: * => Implemented in GMP. Apart from using the existing functions, we can look into implementing the other functions (non starred) to complete the `combinatorial` module.

Apart from the available sources for the special numbers in gmp, I've looked for Bernoulli number, which is implemented as `bernoulli` in sage math[16][17] The implementation depends on GMP and NTL. We can look into using it for our purpose.

### Implementation Details
If we look in terms of SymPy implementations, the project in general consists of 2 phases:

1. Implementing Factorial and equivalent functions (`factorial` module in SymPy)
1. Implementing Special Numbers:( `numbers` module in SymPy) 

_Factorial Module:_
As mentioned in Project Details, the Factorial module consists of  mix of functions already implemented in GMP and some yet to be implemented such a `subfactorial` which is essentially derangement; rising factorial and falling factorial.

The overall class structure for each of these can be similar to existing function definitions in CSymPy for instance (`sin`,`cs`)

_Numbers Module:_
The following functions from the numbers module are planned to be implemented Fibonacci, Lucas, Bernoulli, Catalan Numbers. Catalan numbers have a dependency of Binomial Numbers so the numbers module will essentially be started after the Factorial Module. 

### Example of Working Prototype:

    RCP<const Integer> i1 = integer(1);
    RCP<const Integer> i10 = integer(10);
    RCP<const Integer> i8 = integer(8);
    RCP<const Symbol> x = symbol("x");  
    assert(eq(catalan(*i8), integer(1430)));
    assert(eq(subfactorial(*i8), integer(14833));            
    assert(eq(factorial(*i8), integer(40320));
    assert(eq(binomial_coefficient(*i10,*i8), integer(45));
    assert(eq(factorial2(*i8), factorial(factorial(*i8));
    assert(eq(risingfactorial(*i1,*i8), factorial(*i8));
    assert(eq(risingfactorial(*x,*i2), mul(add(mul(x,i1),1),x));
    
### References

1.  http://en.wikipedia.org/wiki/Jacobi_symbol
1.  http://en.wikipedia.org/wiki/Legendre_symbol 
1.  http://en.wikipedia.org/wiki/Fibonacci_number 
1.  http://en.wikipedia.org/wiki/Lucas_number 
1.  http://en.wikipedia.org/wiki/Binomial_coefficient 
1.  https://gmplib.org/manual/Binomial-Coefficients-Algorithm.html#Binomial-Coefficients-Algorithm
1.  https://gmplib.org/manual/Fibonacci-Numbers-Algorithm.html#Fibonacci-Numbers-Algorithm  
1.  https://gmplib.org/manual/Lucas-Numbers-Algorithm.html#Lucas-Numbers-Algorithm 
1.  https://gmplib.org/manual/Factorial-Algorithm.html#Factorial-Algorithm
1.  http://en.wikipedia.org/wiki/Factorial 
1.  https://github.com/sympy/sympy/blob/master/sympy/functions/combinatorial/factorials.py 
1.  https://github.com/certik/csympy/blob/master/src/ntheory.h 
1.  http://en.wikipedia.org/wiki/Pochhammer_symbol  
1.  http://www.luschny.de/math/factorial/FastFactorialFunctions.htm 
1.  https://github.com/certik/csympy/blob/master/src/functions.h 
1.  http://arxiv.org/pdf/0807.1347v2.pdf 
1.  http://web.maths.unsw.edu.au/~davidharvey/code/bernmm/ 