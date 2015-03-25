# About Me

## Basic Information : 

Name : Isuru Fernando

Email : isuruf@gmail.com

Github : isuruf

Timezone : UTC + 0530

University : University of Moratuwa, Sri Lanka

## Personal Background : 

I am a 3rd year undergraduate of Department of Computer Science and Engineering at University of Moratuwa. I am currently doing a 6 month internship at WSO2 Inc, an open source organization also involved in this year's Google Summer of Code and will complete it in mid April.

I have been programming for about 3 years now. I started with C and have used Java and Mathematica for programming competitions and undergraduate courses. Thilina introduced me to CSymPy last July, and I have been contributing to CSymPy ever since. I learned a lot from contributing to CSymPy including C++ and Python which I had used occasionally and learnt Cython as well. The operating system I use is Ubuntu 14.04 and use gedit as the editor to code for CSymPy and now use PyCharm to edit code for Sage. I have been using sage for 4 months now.

## Patch Requirement

I have made 29 Pull Requests to CSymPy out of which 28 were merged. See [here](https://github.com/sympy/csympy/pulls?q=is%3Apr+author%3Aisuruf+is%3Aclosed). Among them include Cwrappers, ntheory, cmake, expand, type_code, benchmarks, travis and python wrappers.

# Project: CSymPy - Make Sage use CSymPy as a symbolic engine

## Introduction

Sage uses Pynac as its main symbolic engine and also uses SymPy and Maxima for symbolic manipulation. The goal of this project is to integrate CSymPy into Sage. CSymPy is a fast symbolic manipulation library written in C++. It depends only on GMP library for integer arithmetic (Optionally Arb library for arbitrary precision evaluations) and uses cmake as its build tool.

The reason for including CSymPy in Sage is that it is much faster than what is already there at Sage. Several benchmarks from http://wiki.sagemath.org/symbench are run on CSymPy and compared against Sage and SymPy. See, [here](https://gist.github.com/isuruf/157103ec8ff862799a7c). TODO:Add a graph. As seen from the timings CSymPy is 6 times or more faster in all of the benchmarks tested. 

A big long term goal for CSymPy is to become the default symbolic manipulation engine of Sage. Currently, CSymPy lacks some of the functionality of Pynac. With this project, when CSymPy is integrated into Sage, the functionality lacking in CSymPy can be identified and then those could be implemented in it. 

**Goals.**

**Make an optional spkg package for CSymPy**

First, existing CMake experimental spkg package has to be updated. CSymPy requires CMake version >= 2.8. Current experimental package's version is 2.4 and it needs to be updated so that it works across all supported platforms. (Current version does not build on Ubuntu 14.04 and needs a patch to the source to make it work). There was [interest](https://groups.google.com/forum/#!searchin/sage-devel/cmake$20certik/sage-devel/eOdhP1HZtIo/P_wWFHx97N0J) into getting CMake into Sage and some standard packages stopped moving in to CMake as it was in experimental packages and not building in supported platforms. Getting CMake into Sage can help a number of packages including CSymPy. 

Next step would be to implement `_sage_` methods in CSymPy Python wrappers. These methods would convert CSymPy objects into Sage/Pynac. Pynac uses Sage's `Integer` class, `Rational` class etc. which uses GMP under the hood. Since CSymPy also uses GMP for `CSymPy::Integer`s, `CSymPy::Rational`s, `CSymPy::Complex` etc, conversion would copy the GMP type from CSymPy's objects. 

These steps can make CSymPy be used in Sage python shell (Sage integer wraps integer literals with Integer(), so conversion from Sage Integer to CSymPy Integer is needed) and then converted into Sage's objects for further processing. For full interoperability, a `csympy_converter` in Sage has to be implemented to convert from Sage/Pynac to CSymPy. Like in `_sage_` methods in CSymPy, these would copy the GMP type from Sage objects to CSymPy objects. Expressions will be made from scratch using basic arithmetic operators as the internal representations may differ.

**Make CSymPy accept arbitrary Python objects**

Conversion to and from Sage is necessary for all types supported by CSymPy as it would benefit from the performance of the algorithms in CSymPy for symbolic manipulation. Sage types not supported by CSymPy has to interact with the CSymPy types. To do this, I will follow Pynac. A new Number class (PyNumber) will be introduced. PyNumber class would accept `CommutativeRingElement` objects and use Python/C API to call Python operators from within the C++ library and also convert CSymPy Number types to Python objects for automatic simplification. 

Although not a goal of this project, PyNumber class will also be useful for SymPy as currently only supported types are converted into CSymPy from SymPy. This would open the path to use CSymPy as the core of SymPy and will benefit from CSymPy's speed. 

I recently implemented a FunctionWrapper class take in any SymPy function Python object. This class needs to be improved to be used as a wrapper for Sage `Function` 

**Figure out how to make CSymPy interact with other packages without conversion and start work**

Making CSymPy interact with other packages without conversion is a big long-term goal for the CSymPy project. A goal of this GSoC project would be to start having some basic functionality so that this work could be continued after the GSoC project. As a start Sage `Function` will be modified to use CSymPy optionally. (At the moment Sage `Function`s returns a Pynac object)

**Implement missing methods in CSymPy**

CSymPy is missing a lot of functions that needs to be included. Some functions that needs to be implemented are `as_real_imag` to get a tuple of real part and imaginary part, `free_symbols` to return the symbols that the expression depends on and Infinities classes.



## TimeLine

* Week 1
  * Update cmake spkg package and implement `_sage_` methods in CSymPy Python wrappers for conversion from CSymPy to Sage/Pynac

* Week 2
  * `csympy_converter` in Sage to convert from Sage/Pynac to CSymPy.

* Week 3
  * Make sure CSymPy builds on all fully supported operating systems.

* Week 4, 5
  * Implement `PyNumber` class to handle python objects of type `CommutativeRingElement`

* Week 6
  * Mid Evaluations
  * Use MPFR for evaluations and handle conversions

* Week 7
  * Improve the `CSymPy::FunctionWrapper` class to handle Sage's `Function`s

* Week 8, 9
  * Modify Function to return a CSymPy object optionally. 

* Week 10, 11, 12
  * Implement some missing methods in CSymPy.
    * `as_real_imag`
    * `free_symbols`
    * `Infinity`
    * `Floor`, `Ceiling`
    * `trig_expand`
    * Rebuild expression from args
    * `evaluate=False` for all classes and `doit()`