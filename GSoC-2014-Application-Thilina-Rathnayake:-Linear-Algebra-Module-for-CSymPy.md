# Preliminaries

### About Me

Name: Thilina Rathnayake

University: University of Moratuwa, Sri Lanka.

Email: thilinarmtb@gmail.com

Github: thilinarmtb

IRC: thilinarmtb on freenode

I am a 3rd year undergraduate in Computer Science and Engineering Department, University of Moratuwa. Currently I am undergoing my compulsory training period for completing my degree. This will end in late April leaving me enough time to get ready for my GSoC project If I am selected. I will be able to work 40 hrs a week on the project.

### Personal Background

I have been programming for about six years now. I started programming with C and then learned C++ and after playing around with a few languages, ended with Python. Currently, I am little bit interested in Cython too. At present, most of my coding is being carried out with C++ and python. Recently, I stopped using IDEs for development since they just make things complicated. I respect the KISS principle, Keep it simple, stupid. This made me switch to a simple gedit environment with some cool extensions for development and found this arrangement extremely easy to work. I have worked under three different Linux flavours within past years. I started with Ubuntu then switched into Fedora and Debian respectively. Currently I am using Ubuntu again.

I have been using python for problem solving. I also use scikit-learn for kaggle competitions with numpy and scipy. My favourite feature in python is that it's simplicity. 

Python feature and SymPy feature.

I participated in last year's GSoC and got accepted by SymPy to develop a Diophantine equation module. I successfully completed the project. A Lot of information about the project can be found in my blog [2].

### Patch Requirement

To be updated.

# Project: Linear Algebra Module for CSymPy

## Introduction

Linear Algebra is a branch of mathematics dealing with vector spaces and linear mappings[1]. A vector space is a collection of vectors and vectors are defined using elements from a Field. These elements are known as scalars. A linear mapping *T* is a function from a vector space *V* to a vector space *W* so that the for any vectors **v1**, **v2**, **v** belong to *V* and scalar *a* we have *T*(**v1** + **v2**) = *T*(**v1**) + *T*(**v2**) and *T*(*a* **v**) = *a* *T*(**v**). If the dimension of the vector space *V* is *n* and the dimension of vector space *W* is *m* this relation can be represented by the equation **T = Av** where **A** is a *m x n* Matrix. In addition to this there are numerous concepts related to vectors and vector spaces like inner product spaces, span and basis and many more. 

Linear algebra is widely used by many professionals like statisticians, physicists, biologists, computer scientists, engineers, and social scientists. It's also widely used in simulations and modeling. Perhaps the most interesting application of linear algebra is to solve a system of linear equations. A system of linear equations can be represented in Matrix notation as **Ax = b** where **A** is the coefficient Matrix , **x** and **b** are column matrices representing the variables and the constant terms respectively. Determinants, Cramer's rule and Gaussian elimination can be used to solve a system of linear equations and several other techniques are available depending on the domain of the solutions.

Currently there are various libraries available which have been specifically designed to perform Linear Algebraic algorithms. Most of them focus on numerical calculations rather than the symbolic calculations. There are very fast numerical libraries like LAPACK [2] which is written in Fotran 90. Also there are C++ libraries like Armadillo [3], LELA [4] and Linbox [5]. Armadillo is designed for numerical calculations while Linbox does both numerical and symbolic calculations.

CSymPy is a standalone library for symbolic manipulation written in C++ and aims to be used by SymPy through Python wrappers. Main advantage of using CSymPy when compared with SymPy is the speed boost we get due to C++. This comes handy in places where users find SymPy rather slow, like in Matrix manipulation and solving linear systems. Also, there is a need to restructure the current Matrix implementation in SymPy similar to the Polynomial module. Both of these problems can be solved through the proposed project. 

## Current state of the Art
## Module Architecture
## Representation
## Deliverables

# References
[1] http://en.wikipedia.org/wiki/Linear_algebra

[2] http://thilinaatsympy.wordpress.com/

[3] http://www.netlib.org/lapack/

[4] http://arma.sourceforge.net/

[5] http://www.singular.uni-kl.de/lela/

[6] http://linalg.org/linbox-html/index.html