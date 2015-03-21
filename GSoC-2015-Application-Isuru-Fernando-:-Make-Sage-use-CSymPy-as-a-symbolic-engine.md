# About Me

## Basic Information : 

Name : Isuru Fernando

Email : isuruf@gmail.com

Github : isuruf

## Personal Background : 

I am a 3rd year undergraduate of Department of Computer Science and Engineering at University of Moratuwa. I am currently doing a 6 month internship at WSO2 Inc, an open source organization also involved in this year's Google Summer of Code and will complete it in mid April.

I have been programming for about 3 years now. I started with C and have used Java and Mathematica for programming competitions and undergraduate courses. Thilina introduced me to CSymPy last July, and have been contributing to CSymPy ever since. I learned a lot from contributing to CSymPy including C++ and Python which I had used occasionally. The operating system I use is Ubuntu 14.04 and use gedit as the editor to code for CSymPy.

## Patch Requirement

I have made 29 Pull Requests out of which 28 were merged. See [here](https://github.com/sympy/csympy/pulls?q=is%3Apr+author%3Aisuruf+is%3Aclosed). Among them include Cwrappers, ntheory, cmake, expand, type_code, benchmarks, travis and python wrappers.

# Project: CSymPy - Make Sage use CSymPy as a symbolic engine

## Introduction

Sage uses Pynac as its main symbolic engine and also uses SymPy and Maxima for symbolic manipulation. The goal of this project is to integrate CSymPy into Sage. CSymPy is a fast symbolic manipulation library written in C++. It depends only on GMP library for integer arithmetic (Optionally Arb library for arbitrary precision evaluations) and uses cmake as its build tool.

The reason for including CSymPy in Sage is that it is much faster than what is already there at Sage. Several benchmarks from http://wiki.sagemath.org/symbench are run on CSymPy and compared against Sage and SymPy. See, https://gist.github.com/isuruf/157103ec8ff862799a7c. TODO:Add a graph. As seen from the timings CSymPy is 6 times or more faster in all of the benchmarks tested. 

A big long term goal for CSymPy is to become the default symbolic manipulation engine of Sage. Currently, CSymPy lacks some of the functionality of Pynac.

Goals
* Make an optional spkg package for CSymPy
  * Update cmake spkg package
  * Implement `_sage_` methods in CSymPy Python wrappers for conversion from CSymPy to Sage/Pynac

* Implement `csympy_converter` in Sage to convert from Sage/Pynac to CSymPy.

  Pynac uses sage's `Integer` class, `Rational` class etc. which uses GMP under the hood. Since CSymPy also uses GMP for `CSymPy::Integer`s, `CSymPy::Rational`s, `CSymPy::Complex` etc, conversion would copy the GMP type and vise versa.

* Implement a `PyNumber` class to handle python objects of type `CommutativeRingElement`

  `PyNumber` class would inherit from Number and would store a python object. Basic operators would use the Python operators using Python/C API after converting the other to a pyobject. 

* Improve the `CSymPy::FunctionWrapper` class to handle Sage's `BuiltInFunction`s

* Implement missing methods in CSymPy that are in Pynac.
  * Infinities