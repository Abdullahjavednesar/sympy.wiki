## Title

Efficient Groebner bases and their applications

## Name and Contact Info

1. Zamrath Nizam
1. e-mail: zamiguy.ni@gmail.com
1. IRC: zami
1. gitter: Zamrath
1. Skype: zamrath.nizam
1. Phone No: Will be provided upon request

## Abstract

SymPy is an emerging Computer Algebra System (CAS) which provides a platform to deal with symbolic mathematics. This is completely written and used in Python. Currently it has Groebner bases supports with implementation of Buchberger and F5B algorithms but not at the most efficient method to date. This proposal is to improve the efficiency of the Groebner base computation by adding F4 algorithm to the pool and analyze which approach is better in differing contexts. 

## Community at large

SymPy is a platform where users can easily compute symbolic mathematical operations such as symbolic integration, differentiation, etc even for multivariate polynomials. Python itself a handy language which comes with rich inbuilt libraries. SymPy is also can be considered as another module for Python which does not require building needs on the project platform. i.e. simply can be run in anywhere a python script can run. Even more when it comes to extend the code in SymPy, the readability challenges any other language. 

Groebner basis is one of the most important tool in Linear algebra which is being used in symbolic integration, homogenization/finding projective closure, testing for ideal membership, finding the initial ideal(which gives us lots of information), multivariate polynomial LCM and GCD computation, rational expression manipulation, solving system of equations, etc. Groebner bases computation is implemented in two algorithms so far namely Buchberger and F5B. But these algorithms take considerable amount of resources when the dimensionality of the context (matrices) gets charged up. Recent invention of F4 algorithm along with F5 for computing Groebner bases makes these pitfalls to overcome. Burchberger is improved to F4 by eliminating useless s-pairs and F4 is improved to F5 which reduces the size of matrices for computation. In this way, the computation efficiency of all the dependable modules could be improved.

## Me and My Project

This project is intended on introducing new algorithms to overcome the hurdles present in latest Groebner bases computation. Of course the present algorithms are way better than naive ones. Normally these algorithms compute s-pairs in order to determine whether there is a Groebner basis.

1. Example:
1. g1,...,gt ∈ S 
1. sij = Sum [fk^(ij)gk+h(ij)] #an s-pair
1. The set S is a Groebner basis if and only if all the h(ij)s are zero.

This computation proceeds for all possible s-pair with one-by-one reduction in Buchberger whereas F4 suggests this reduction can be extended up to many by eliminating useless s-pairs simultaneously.

Example:
Solving the min-rank problem for five 6x6 matrices and rank deficiency at least 2, Groebner basis calculation would yield 53 seconds in Buchberger and 1.3 seconds in F5. With 7x7 matrices yield 1000+ seconds and 6.4 seconds respectively. [reference]

This discrepancy will be even higher as the matrices grow. When this bottleneck exists the dependent calculations also get slowed for higher magnitude computations. Therefore it is suggested to improve the efficiency of algorithms dealing with Groebner basis.

Another thought in this project is to laying an algorithm which determines the best suited approach to compute Groebner bases in differing contexts. This can be done using more powerful reduction techniques such as Sugar method.

[more to add] 

## Me

I am a third year undergraduate student who is pursuing Electronic and Telecommunication Engineering BSc(Hons) degree in University of Moratuwa, Sri Lanka. This is my first ever attempt to any GSoC version. I have completed modules related to Linear Algebra, Programming, Modular Software Development, Data Structures and Algorithm, etc. Familiar with Python and with any other basic language. For further reference see this [patch](https://github.com/sympy/sympy/pull/7236) set for this [issue](https://github.com/sympy/sympy/issues/6322). Apart from these, have experience in real time programming competitions such as IEEEXtreme, Google CodeJam, FB HackerCup, etc.

As of me I am particularly keen on programming stuffs as well as mathematics and hence it would be an intriguing one off experience to deal with both ends in one platform. I have determined to devote 40 hours per week but could get altered with magnitude of 10 hours but could compensate with some overtime works.