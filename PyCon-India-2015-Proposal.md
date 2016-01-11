# Information

* Proposal Link: https://in.pycon.org/cfp/pycon-india-2015/proposals/symbolic-computation-with-python-sympy/
* Workshop Website: http://iamit.in/sympy-tutorial/
* Place: NIMHANS Convention Center, Bangalore, India
* Workshop Date & Time: 2nd October, 2015 : 1:00 PM (Room No: 02)

# Symbolic Computation with Python using SymPy

In this tutorial we will introduce attendees to SymPy, a computer aided algebra system (CAS) written in Python. We will show basics of constructing and manipulating mathematical expressions in SymPy, the most common issues and differences from other computer algebra systems, and how to deal with them. In the last part of this tutorial, we will show how to solve practical problems with SymPy. This will include showing how to interface SymPy with popular numeric libraries like NumPy.

Attendees will take home an introductory level understanding of SymPy. This knowledge should be enough for attendees to start using SymPy for solving mathematical problems and hacking SymPy's internals (though hacking core modules may require additional expertise).

SymPy is a pure Python library for symbolic mathematics. It aims to become a full-featured computer algebra system (CAS) while keeping the code as simple as possible in order to be comprehensible and easily extensible. SymPy is written entirely in Python and does not require any external libraries. The tutorial will cover the following topics and more.

```
Introduction
    What is Symbolic Computation?
    A More Interesting Example
    The Power of Symbolic Computation
    Why SymPy?
Gotchas
    Symbols
    Equals signs
    Two Final Notes: ^ and /
Basic Operations
    Substitution
    Converting Strings to SymPy Expressions
    evalf
    lambdify
    Printing
    Printers
    Setting up Pretty Printing
    Printing Functions
    Simplification
    simplify
    Polynomial/Rational Function Simplification
    Trigonometric Simplification
    Powers
    Exponentials and logarithms
    Special Functions
Calculus
    Derivatives
    Integrals
    Limits
    Series Expansion
    Finite differences
    Solvers
    A Note about Equations
    Solving Equations Algebraically
    Solving Differential Equations
Matrices
    Basic Operations
    Basic Methods
    Matrix Constructors
    Advanced Methods
Advanced Expression Manipulation
    Understanding Expression Trees
    Recursing through an Expression Tree
```

# Prerequisites:

The tutorial will only assume a basic knowledge of Python. No prior knowledge of SymPy or other Python libraries is required, although it is suggested that attendees be familiar with the IPython notebook. A mathematical knowledge of calculus is recommended.

We recommend that the attendees install the Anaconda Python distribution which includes SymPy, NumPy, and IPython. Once Anaconda is installed simply type the following in a terminal to install the necessary packages:
```
$ conda install numpy ipython-notebook sympy
```
Other alternative installation instructions can be found here: http://docs.sympy.org/dev/install.html

# Content URLs:

SymPy team has developed and delivered many talks and tutorials at SciPy and other conferences. 
We are constantly building on new content and improving the present at the same time. 
The website for the workshop at PyCon India 2015 is [here](http://iamit.in/sympy-pycon/). 
You can find the introduction slides [here](http://iamit.in/sympy-pycon/pycon2015.pdf), the sphinx tutorial [here](http://iamit.in/sympy-pycon/html/) and the exercises in form of IPython notebooks [here](http://nbviewer.ipython.org/github/aktech/sympy-pycon/tree/master/PyCon%20material/tutorial_exercises/). 
Note: that the notebooks are hosted statically, you can download from [here](http://iamit.in/sympy-pycon/tutorial_exercises.zip) and run locally to have an interactive session.

# Speaker Info:

SymPy India developers will be conducting the workshop: 

* [Harsh Gupta](https://github.com/hargup/), a student of IIT-Kharagpur, wrote the new symbolic solvers module for SymPy. He is mentoring a GSoC student and also is a previous GSoC-cer at SymPy. 
* [Sudhanshu Mishra](https://github.com/debugger22), a student of BITS Goa, core developer at SymPy
* [Sumith](https://github.com/sumith1896), a student of IIT-Bombay, currently implementing Polynomial module as his GSoC project for SymEngine. 
* [Sartaj Singh](https://github.com/leosartaj), a student of IIT-BHU Varanasi, GSoC-cer at SymPy 
* [Amit Kumar](https://github.com/aktech), a student of DTU, GSoC-cer at SymPy 
* [Shivam Vats](https://github.com/shivamvats/), a student of IIT-Kharagpur, GSoC-cer at SymPy/SymEngine 
* [Abinash Meher](http://github.com/abinashmeher999), a student of IIT-Kharagpur, GSoC-cer at SymEngine 
* [Sahil Shekhawat](github.com/sahilshekhawat), a student at IIIT Delhi, GSoC-cer at PyDy/SymPy 

# Speaker Links:

* Workshop resource website: http://iamit.in/sympy-tutorial/
* Resource repository: https://github.com/aktech/sympy-tutorial 
* SymPy website: http://www.sympy.org/en/index.html 
* SymPy live: http://live.sympy.org/ 
* GitHub repository: https://github.com/sympy/sympy 