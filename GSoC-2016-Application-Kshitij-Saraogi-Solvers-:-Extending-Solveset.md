# About Me
Basic Information
------
**Name**: Kshitij Saraogi  
**University**: Indian Institute of Technology, Kharagpur  
**Major**: Mathematics and Computing   
**Email**: kshitijsaraogi@gmail.com  
**Github/IRC** : kshitij10496  
**Blog** : #TODO  
**Time Zone** : IST (UTC + 5:30)

Personal Background
------

I am Kshitij Saraogi, a second year undergraduate student at IIT Kharagpur, India. I'm pursuing a degree in Mathematics and Computing.I have taken courses on Discrete Mathematics, Set Theory, Higher Algebra, Linear Algebra, Numerical Methods, ODE and PDE. I am also familiar with real and complex analysis. In addition to this, I have a basic idea of abstract algebra as well.

Programming Details
-------
I work on Ubuntu 15.10 with Vim as my primary editor. I like Vim because of the simple reason that it is a _modal_ editor. The different modes make navigating the files with the keyboard a lot faster. Also the fact that each key on the keyboard has a different meaning in each mode intrigues me.

I was introduced to Object Oriented Programming at an early age and I have been coding for nearly 6 years now. I started with Java and then followed it up with C. I switched to Python last summer due to it’s intuitive syntax. 

Favourite features of Python:  
- High emphasis on code readability (PEP 008).
- Given my past experiences with Java and C, I find Python’s dynamic type system quite amazing. 
- Python can be used for a broad range of programming tasks, from little shell scripts to building a web applications to scientific uses. It may not be as good at any of those as a purpose-built programming language but it can do all of them, and do them well. This is why I appreciate the power of this interpreted, dynamic language.
I started to find the fun in programming because of Python.

SymPy has so many wonderful features. Out of all the cool features of SymPy, what amazes me the most are the `ConditionSet` and `ImageSet` classes. 

- The _ConditionSet_ object represents a set of elements, in a given super set, which satisfy a given condition. Apart from the wide range of application this can be used for, I was intrigued by its most basic application : containing an variable in an Interval.
For example, the complete solution of `Abs(x) - n = 0`
we need something like `{- n, n}` given n >= 0
This can be achieved by ConditionSet with something like:
`{x | x ∊ {-n, n} ∧ (n ∈ [0, ∞))}`

- An _ImageSet_ object represents the image of a `Set` under a mathematical function.  This can be used for such wide variety of operations on a whole set of numbers. For example, if we want an object to represent all the rational numbers, it is as simple as `ImageSet(Lambda((x, y), x/y), S.Integers * S.Naturals)`. Without an `ImageSet` object, doing this would have been a lot complex.

Also, I am familiar with using Git version control system and Github.
I have been using them for the past 6 months and learnt them through practice.  
I have set up my development environment and am familiar with SymPy’s workflow.  
If I get stuck, I search it up, read about it at Stack Overflow, and come up with a solution.

Contributions to SymPy
--------
**Pull Requests**:
**Bugs Reported**:

The Project
----------

Brief Overview
-------------
Solving equations is a quintessential feature of any Computer Algebra System. And being able to solve a variety of equations, with accuracy, adds new dimensions to the system. 
In order to understand what needs to be done, we need to know exactly what has already been done. There have been 2 Google Summer of Code Projects on Solvers in the last couple of years.

In 2014, Harsh Gupta during his Google Summer of Code project improved Solvers and wrote a new submodule named solveset. The aim of this new module was to replace `solve` when it is mature enough. For this, Harsh rewrote the univariate solver, and built the basic Set infrastructure to support the solutions returned for solveset. 

In 2015, Amit Kumar extended the `solveset` module to support solving System of Linear Equations by adding the `linsolve` solver. Amit also built a ComplexPlane class, the Complex Set infrastructure, in order to represent the regions of Complex domain.
He started replacing solve with solveset in the codebase, with the idea of making a smooth transition from solve to solveset. However, Harsh figured out that the solveset is vunerable to API changes, so it's not advisable to replace solve with solveset and the work was halted.

The major issues with merging solveset with solve are that the lack of solvers for univariate Transcendental Equations and Multivariate equations. I, on my part, intend to implement these and a few more solvers to extend the solveset module and make it more robust.


The Plan
--------

Basic Idea
------------

The Execution
-------------

Timeline
--------

References
---------