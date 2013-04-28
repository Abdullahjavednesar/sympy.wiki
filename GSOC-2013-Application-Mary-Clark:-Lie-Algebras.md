# Personal Details

My name is Mary Clark.  I'm finishing my first year of my PhD at the University of Glasgow.  

Email: meclark256@gmail.com

github: meclark256

irc: meclark256

I have no real plans for the summer; I'll be doing work on my PhD, but I expect I'll still be about to put 35-40 hours a week into sympy if I am accepted.

# Background and Programming Experience
I graduated in 2012 from the University of Edinburgh with a degree in Mathematics.  In my undergraduate degree, I've taken courses Lie Groups and Algebras, Advanced Group theory, Numerical Algorithms, Fourier analysis, and multiple others, and I did my thesis in representation theory.  As part of my PhD, I've also taken graduate level courses in analysis, geometry and topology, and algebra.  My research is in mathematical physics, and heavily involves Lie algebras.  I also have a strong physics background; I've taken courses in quantum mechanics, general relativity, relativistic quantum dynamics, the Standard Model, and relativistic electrodynamics.

I've been programming in python for the last five or so years.  I've done approximately 80 Project Euler programs in python, as well as doing some of the computer science Coursera courses in python.  I also have experience with Java and C++.  We coded in python during my undergraduate degree, and during the summer of 2011, I had REU at Fermilab where I overhauled a section of the MINERvA experiment's Monte Carlo simulation, which was in C++.  

I usually work on my laptop, which is a Macbook Pro, and my editor of choice is vim.  Possibly my favourite feature of python, besides its general ease of use, is the fact that you don't need to declare a size for your lists.  I'm honestly not sure what is the most advanced feature of python that I've used;  perhaps classes?  

## Patch requirement
[Here](https://github.com/sympy/sympy/pull/1810/files#r3082447) is the patch I've done; it was adding information about some of the named groups.

#Project

Lie algebras (and by extension) Lie groups are an integral part of mathematics.  Lie groups allow for expressing continuous symmetries for geometric objects; Lie algebras are the linearisation of Lie groups, and are much easier objects with which to work.  Furthermore, Lie algebras come up all over mathematics.  My research currently makes use of Lie algebras and Weyl groups, and is to do with lattice paths.  Another example is the correspondence between finite cluster algebras and Cartan-Killing classification of semisimple Lie algebras and finite root systems.

Unfortunately, for higher dimensions, (i.e. > n = 3 or so) working with Lie algebras can be computationally difficult.  Computation of the root system, the simple roots, reflections, and working with the Cartan matrix can all be computationally intensive when you get into the higher dimensions.  

Have a Lie algebra module in Sympy will make it attractive for mathematicians working in research, as well as attractive to students and others who need to do computations involving these objects.  This module will also have applications to other areas of sympy, such as the quantum mechanics module, since working with symmetries will be easier using this module, because the most common symmetry groups are covered with the classical Lie algebras.

## Deliverables
* Output the root system of the Classical and Exception Lie algebras for a given dimension $n$
* Allow basic operations on the roots: addition, subtraction, etc
* Output the simple roots
* Return the Weyl group of the Lie algebra
* Output the Cartan matrix and the Dynkin diagram
* Return the rank of a given Lie algebra, and whether or not it is finite
* Return the Coxeter matrix
* Return the commutation relations of the basis of the algebra

These functions are all intrinsic properties of the simple Lie algebras.   The classical algebras I want to implement are the A, B, C, and D series.  I will also implement the Exception Lie algebras, which are G2, F4, and E6, E7, and E8.   The A (n >=1) series corresponds for a given n to the special unitary group SU(n+1). The B (n >= 2) series corresponds to the special orthogonal group, SO(2n+1).  The C (n >= 2) series corresponds to the symplectic group, Sp(2n).  The D (n >= 4) series corresponds to the special orthogonal group SO(2n).

## The specifics

I'd like to implement the following three classes:

* CartanType
* RootSystem
* WeylGroup

Additionally there would be sublcasses in CartanType to implement the Cartan Matrix and the Dynkin diagram.   Obviously there will also be classes for each of the types of Lie algebras, called Type_A, Type_B, 

### CartanType


