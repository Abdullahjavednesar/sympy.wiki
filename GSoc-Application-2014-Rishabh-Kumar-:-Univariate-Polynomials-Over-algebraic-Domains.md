# About Me
My name is Rishabh Kumar, a first year undergrad at IIT Roorkee, India. I am pursuing a degree in Applied Mathematics.
Email:kris.kr296@gmail.com
github:rishabhkumar296

***

# Project Idea
## Introduction:
currently sympy features efficient univariate polynomial arithmetic, GCD and factorization over Galois fields and integers (rationals). But this is however inefficient for symbolic integration and symbolic simplifications.In order to eradicate the computational problems, I will start with implementing a new system of representation for univariate and multivariate polynomials.Then, I will work on to merge ring() with poly to ensure proper storage of polynomials.Then after the implementation of the new system of representation of polynomials , I will move on to implement efficient arithmetic algorithms.Since I am changing the method of representation of the polynomial , I have to restructure the algorithm for addition and division, while at the same time I will rewrite the multiplication algorithm to implement the more efficient heap based multiplication. After successfully completing the above task, I will re-implement the modular GCD computation under my new system of representation. Further, I intend to properly complete Katja Sophie's previous summer work which have been listed under TODO in the heuristic.py and modulargcd.py.I will complete my work with implementation of factorization of univariate polynomials over the discussed domains by using groebner bases to calculate the minimal polynomial. I will be making extensive use of the groebner basis module and writing some new functions to help me code in and code out.A more detailed version of the above is given below.  
## New Representation
Currently , the method of representation used by sympy for polynomials is 


    >>> f=Poly(x**3+2*x**2+x+y)
    >>> f.rep
    DMP([[1], [2], [1], [1, 0]], ZZ, None)
    >>> f=Poly(3*x**7+4*x**3+x+5)
    >>> f.rep
    DMP([3, 0, 0, 0, 4, 0, 1, 5], ZZ, None)
    >>> f=Poly(x**6*y**5*z**4+4*x+3*y+z)
    >>> f.rep
    DMP([[[1, 0, 0, 0, 0], [], [], [], [], []], [[]], [[]], [[]], [[]], [[4]], [[3], [1, 0]]], ZZ, None)       #not efficient

I intend to modify the way of representation and distinguish the representation of univariate and multivariate polynomial.   
firstly in univariate case the method of representation will be


    >>> f=Poly(4x**3+5*x**2+6x+7)
    >>> f.rep
    UV([[4,[3]],[5,[2]],[6,[1]],[7,[0]]],ZZ,None)
    >>> f=Poly(y**10+2*y**3+3*y**2+y+1)
    >>> f.rep
    UV([[1,[10]],[2,[3]],[3,[2]],[1,[1]],[1,[0]]],ZZ,None)


the representation in case of multivariate polynomial will be:


    >>> f=Poly(x**6*y**5*z**4-4*x+3*y+z)
    >>> f.rep
    MP([1,[14,6,5,4]],[-4,[1,1,0,0]],[3,[1,0,1,0]],[1,[1,0,0,1]],ZZ,None)


In order to do so, I will start with merging ring() with poly as any polynomial.Presently by default, any polynomial is stored as the dense polynomial by using the DMP (Dense Multivariate Polynomial) representation , which is not efficient for carrying out operations on sparse polynomial. For sparse polynomial, we have to use ring().Thus it will help us to distinguish between the dense and sparse representation of polynomial.The new method of representation will aid us to preform integration and differentiation more efficiently .For example in case of differentiation,diff(f, x) is a loop that multiplies the coefficient with the degree and updates the exponent of x and the total degree (if present) using one subtraction. 
  
## Arithmetic Algorithm
After changing my method of representation , I will start to rewrite the currently used arithmetic algorithm to implement the new way of representation.
### Addition 
here is a brief pseudo code for the addition under the new way of representation.
   

     poly(f)=A0*x**a0+A1*x**a1+A2*x**a2+..............+An*x**an [polynomials are arranged in such a manner that ai>a(i+1)]  
    poly(g)=B0*x**b0+B1*x**b1+B2*x**b2+..............+Bn*x**bn
    result=C0*x**c0+C1*x**c1+...................+Cn*x**cn
    k=0
    i=1
    j=1
    while(i<=n and j<=m)
    {
    k++
    if(ai<bj){
	    Ck=Bj
	    ck=bj
	    j++}
    if(ai>bj){
	    Ck=Ai
	    ck=ai
	    i++}
    if(ai==bj){
	    Ck=Ai+Bj
	    ck=ai
	    if(Ck==0)
		    k--
	    i++
	    j++
	    }
    }


The order of this algorithm is (m+n) where m and n are the distinct powers in the polynomials.The given algorithm is also applied to the operation of subtraction.
### Multiplication
Currently sympy uses karastuba algorithm for multiplication of high degree(n>100) sparse polynomials or else uses an algorithm with order n**2*m.I intend to apply the heap based multiplication algorithm to compute the multiplication of 2 univariate polynomials. The order of this algorithm is m*n*log(n) where we can choose n<m.I will start with rewriting the current implementation of Mul function.The major part of the algorithm can be found out at page 4 of the following [document](http://www.cecm.sfu.ca/personal/monaganm/teaching/TopicsinCA11/johnson.pdf) . The main task to make this algorithm work is to use the heap data structure.I plan to implement it in the following way:


    class heap(number):
        H=[]    #initialize heap
        heap_length    #length of heap
        def __init__(cls,number):
            H._insert(number)
            H._heapify
        def _insert(self,number):
           #insert the number into the heap
        def _delete_max(self):
           #pops the largest element
        def _heapify(self):
           # maintains the heap
        def chain(self):
            #creates holes by deleting h[j] if H[i]=H[j] 


Further, this data structure can be used in future also in sympy. I have not yet decided where to implement this data structure.The future usage of this data structure will decide its place of implementation.After this, I will check for the proper implementation of the new algorithm and representation in the subsidiary multiplication functions such as dup_sqr(f, K)(computes square) and dup_pow(f, n, K)(computes f**n).    

### Division

Currently the division algorithm in sympy uses functions

    dup_add_term(q, c, j, K) #Add ``c*x**i`` to ``f`` in ``K[x]``
    dup_mul_term(g, c, j, K)  # Multiply ``f`` by ``c*x**i`` in ``K[x]`` 
    dup_sub(r, h, K)  # Subtract dense polynomials in ``K[x]``


to compute the division of 2 polynomials.As I will  be changing the method of representation, I will have to restructure the algorithm accordingly. I will start with implementing the new addition algorithm under the new system of representation for dup_add_term(q, c, j, K). Then , moving on, I will implement the new heap based multiplication algorithm for multiplying 2 polynomials in dup_mul_term(q, c, j, K).Moving furthur, I will ensure the proper functioning of subsidiary division functions such as  dup_pquo(f, g, K) (Polynomial exact pseudo-quotient in ``K[X]``) and dmp_pdiv(f, g, u, K) (Polynomial pseudo-division in ``K[X]``).

 
## GCD Of Univariate Polynomials
Currently sympy features efficient algorithm for computing the GCD of univariate polynomials using modular GCD algorithm and has 2 modules for the purpose of calculating GCD (heuristic and modular).Also, sympy uses groebner bases to compute the GCD ofunivariate polynomials. Since the previous work of Katja Sophie was remarkable, it won't be needed to write the interface for the implementation from the scratch.I will start with rewriting the current algorithm under my system of representation.This will include restructuring the algorithm for the methods of both univariate,bivariate and multivariate since the current methods use f.ring(which I will be merging with poly class and working on to implement the new representation) to compute the GCD. After the completion of this, I will focus on the proper completion of previous works by Katja Sophie in the previous GSoc. This will include improving the performance of the function modgcd_bivariate(f, g) and adding support to the algebraic function fields for the function func_field_modgcd(f, g) in modulargcd.py. Further I will extend my work to write a better code for _gcd_interpolate(h, x, ring) so that it doesn't poly representation implementation details in heuristicgcd.py.

   
## Factorization of Univariate Polynomials
Currently, factorization of univariate polynomials is computed by reducing the input polynomial into a primitive square-free polynomial and factoring it using Zassenhaus algorithm.Cyclotomic decomposition is also used to speedup the computations.I wish to factorize the univariate polynomials using min 


***

# Timeline
### Community Bonding Period:
The community bonding period starts from 21st April to 19th May. I personally feel that it is a pretty long time to get acquainted with the community as most of the people who will get selected have been around for quite some time , making pull request, reading documentation and discussing their ideas.During this time, I will research more on groebner basis and field theory. Nevertheless, I will spend time on community bonding and will start working with the poly class.
### 19th May to 5 June:
I will implement my new system of representation in sympy for both univariate and multivariate polynomials. In order to do so, I will have to make major changes in the rings.py, polytools.py , densebasic.py and polyclasses.py . After doing this, I will work on to merge ring() with Poly module.
6 June :first pull request made
### 5 June to 23 June:
After the implementation of the new system of representation, I will work on to implement efficient addition algorithm for the case of univariate polynomials.After completing this , I will  start working on heap class and heap based algorithm for multiplication
24 June : second pull request consisting of new univariate polynomial representation and addition algorithm
### 24 June to 28 June:
Complete the work to implement heap based multiplication algorithm for the case of univariate polynomial.
### 28 June to 6 July:
Finish working on the division of univariate polynomial and hence complete the task of implementing efficient arithmetic algorithm.
7 July: third pull request consisting of multiplication and division.
### 7 July to 19 July:
Implement the modular gcd algorithm for calculating the gcd of univariate polynomial under the new of representation of polynomials.
20 july: fourth pull request
### 20 july to 5 August:
Finish the work of factorization of univariate polynomials over the algebraic domains using Groebner basis.
6 August : Final pull request.
work complete.
### 6 August to 11 August:
Buffer period to make up for potential delays.
### 11 August to 18 August:
As suggested , this week will go into cleaning up code, giving some final touches to the documentation etc.  
***
## Previous Works On The Topic
In 2011 a GSoc application was made by Pavel Fedotov for Multivariate-polynomials-and-factorization. In the previous year during the GSoc,Katja Sophie did a great work by implementing modular GCD algorithm for polynomials over algebraic field.I will like to continue Katja Sophie's some of the leftover work 

# Post GSoc Plans
After the completion of GSoc in August, I will continue to contribute to the development of Sympy in the form of patches and pull request. I will start my post GSoc work with idea to implement my work on the multivariate case. Previously, I have written a new representation for the case of multivariate polynomials but I have done most of my work with the univariate case. I will start my work with improving the algorithm for arithmetic and GCD computation which is based on recursive dense representation . Further , I will dig more into the code to be part of GSoc next year if sympy participates.         

# References
* Linear Algebra by Hoffman and Kunze
* Polynomial , a new data structure by Monagan and Pearce 
* On Factorization of Multivariate Polynomials over Algebraic Number and Function Fields(Mahdi Javadi and Michael Monagan.)
* Parallel Sparse Polynomial Multiplication Using Heaps(Michael Monagan and Roman Pearce)
* A Sparse Modular GCD Algorithm for Polynomial GCD Computation over Algebraic Function Fields(Mahdi Javadi and Michael Monagan)
* http://www.math.ualberta.ca/~hongchen/m422/Chap%206.pdf
* pr of Katja Sophie 
     1. https://github.com/sympy/sympy/pull/2365
     2. https://github.com/sympy/sympy/pull/2281
     3. https://github.com/sympy/sympy/pull/2249