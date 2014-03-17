# Preliminaries

### About Me

Name: Thilina Rathnayake

University: University of Moratuwa, Sri Lanka.

Email: thilinarmtb@gmail.com

Github: thilinarmtb

IRC: thilinarmtb on freenode

I am a 3rd year undergraduate in Computer Science and Engineering Department, University of Moratuwa. Currently I am undergoing my compulsory training period for completing my degree. This will end in late April leaving me enough time to get ready for my GSoC project If I am selected. I will be able to work 40 hrs a week on the project.

### Personal Background

I have been programming for about six years now. I started programming with C and then learned C++ and after playing around with a few languages, ended with Python. At present, most of my coding is being carried out with C++ and python. Very recently, I have found Cython really interesting.

Recently, I stopped using IDEs for development since they just make things complicated. I respect the KISS principle, Keep it simple, stupid. This made me switch to a simple gedit environment with some cool extensions for development and found this arrangement extremely easy to work. I have worked under three different Linux flavours within past years. I started with Ubuntu then switched into Fedora and Debian respectively. Currently I am using Ubuntu again. I hardly ever use Windows and I run Windows on a virtual machine If I have to.  

I participated in last year's GSoC and got accepted by SymPy to develop a Diophantine equation module. I successfully completed the project. A Lot of information about the project can be found in my blog [2].

### Patch Requirement

To be updated.

# Project: Linear Algebra Module for CSymPy

## Introduction

Linear Algebra is a branch of mathematics dealing with vector spaces and linear mappings[1]. A vector space is a collection of vectors and vectors are defined using elements from a Field. These elements are known as scalars. A linear mapping *T* is a function from a vector space *V* to a vector space *W* so that the for any vectors **v1**, **v2**, **v** belong to *V* and scalar *a* we have *T*(**v1** + **v2**) = *T*(**v1**) + *T*(**v2**) and *T*(*a* **v**) = *a* *T*(**v**). If the dimension of the vector space *V* is *n* and the dimension of vector space *W* is *m* this relation can be represented by the equation **T = Av** where **A** is a *m x n* Matrix. In addition to this there are numerous concepts related to vectors and vector spaces like inner product spaces, span and basis and many more. 

Linear algebra is widely used by many professionals like statisticians, physicists, biologists, computer scientists, engineers, and social scientists. It's also widely used in simulations and modeling. Perhaps the most interesting application of linear algebra is to solve a system of linear equations. A system of linear equations can be represented in Matrix notation as **Ax = b** where **A** is the coefficient Matrix , **x** and **b** are column matrices representing the variables and the constant terms respectively. Determinants, Cramer's rule and Gaussian elimination can be used to solve a system of linear equations and several other techniques are available depending on the domain of the solutions.

## Main Focus

Currently there are various libraries available which have been specifically designed to perform Linear Algebraic algorithms. There are very fast numerical libraries like FLINT [3] which is written in C. Also there are C++ libraries like Linbox [4] and LELA [5]. LELA also supports arbitrary precision calculations. Since these are well tested/used libraries, it will make a lot of sense to reuse these libraries rather than re-implementing the algorithms.

Also we should have a fall-back implementation of our own if we run into a situation where a user or a developer doesn't install the external library. Having our own fall-back implementation would help us when developing. It also provides a very modest implementation of the algorithms if a user choose not to install the library. The main concern at this point should be to implement the algorithms for CSymPy's Basic type. Since all the Integers, Rationals, Symbols and Functions in CSymPy are derived from Basic type, the work we do with Basic can easily be reused by these derived types. 

## Python Wrappers
## Fall-back implementation

# References

[1] http://en.wikipedia.org/wiki/Linear_algebra

[2] http://thilinaatsympy.wordpress.com/

[3] http://www.flintlib.org/

[4] http://linalg.org/linbox-html/index.html

[5] http://www.singular.uni-kl.de/lela/

[6] http://linalg.org/linbox-html/index.html