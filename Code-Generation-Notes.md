I am going through the various code generation options for SymPy. Here are
some notes on them.

Note that I plan to improve the code generation, so this document may become
out-of-date (I am writing this on October, 2015). Everything here is based on
the development version of SymPy (unreleased 1.0).

-- Aaron Meurer

# Code Generation Submodules

There are several submodules in SymPy relating to code generation, or
otherwise compiling SymPy expressions down to something that can be used to
numerically evaluate them fast.

## Autowrap

- Created by Øyvind Jensen for his 2010 GSoC project.

- Main functions are `autowrap`, `binary_function`, and `ufuncify`.

- All automatically generates code, writes it to disk, compiles it, and
  imports it into the current session.

- It also automatically converts expressions containing `Indexed` objects into
  summations (tensors).

- `autowrap` creates a wrapper using `f2py` or `Cython` and creates a
  numerical function.

- `binary_function` is similar to `autowrap` except the it creates a symbolic
  function, which is evaluated numerically using `evalf`.

- `ufuncify` creates a numpy ufunc. The `f2py` and `Cython` backends create
  "fake" ufuncs (no type conversion; only works on equal length 1-dim
  arrays). The `numpy` backend (default) creates a real NumPy ufunc.

## Codegen (sympy.utilities.codegen)

This module deals with creating compilable code from SymPy expressions. This
is lower level than autowrap, as it doesn't actually attempt to compile the
code, but higher level than the printers, as it generates compilable files
(including header files), rather than just code snippets.

- The main entry points here are `codegen` and `make_routine`.

- `codegen` takes a list of `(variable, expression)` pairs and a language (C,
  F95, and Octave/Matlab are supported). It returns, as strings, a code file and a
  header file (for relevant languages). The variables are created as functions
  that return the value of the expression as output.

    Example:

    ```py
    >>> [(c_name, c_code), (h_name, c_header)] = codegen([('y', sin(x))], 'C')
    >>> print(c_name)
    y.c
    >>> print(c_code)
    /******************************************************************************
     *                    Code generated with sympy 0.7.7.dev                     *
     *                                                                            *
     *              See http://www.sympy.org/ for more information.               *
     *                                                                            *
     *                       This file is part of 'project'                       *
     ******************************************************************************/
    #include "y.h"
    #include <math.h>

    double y(double x) {

       double y_result;
       y_result = sin(x);
       return y_result;

    }

    >>> print(h_name)
    y.h
    >>> print(c_header)
    /******************************************************************************
     *                    Code generated with sympy 0.7.7.dev                     *
     *                                                                            *
     *              See http://www.sympy.org/ for more information.               *
     *                                                                            *
     *                       This file is part of 'project'                       *
     ******************************************************************************/


    #ifndef PROJECT__Y__H
    #define PROJECT__Y__H

    double y(double x);

    #endif
    ```

- Various flags to `codegen` let you modify things like the project name and
  global variables.

- You can also subclass the CodeGen classes to customize this further.

- `make_routine` creates a `Routine` object, which represents an evaluation
  routine for a set of expressions. As far as I can tell, this is only good
  for internal use by the CodeGen objects, as an intermediate representation
  from SymPy expression to generated code.

## Code printers (sympy.printing)

- This is where the meat of code generation is, the translation of SymPy
  expressions to specific code.

- Supported languages are C (`ccode`), Fortran <95 and >95 (`fcode`),
  Javascript (`jscode`), Mathematica (`mathematica_code`), Octave/Matlab
  (`octave_code`), Python (`print_python`, which is actually more like a
  lightweight version of codegen for Python, and `lambdarepr`, which supports
  many libraries (like NumPy), and theano, if that counts (`theano_code`).

- The code printers are special cases of the other prints in SymPy (str
  printer, pretty printer, etc.).

- An important distinction is that the code printer has to deal with
  assignments (using the `sympy.printing.codeprinter.Assignment` object).

- The various printers also tend to support `Indexed` objects well.

## Summary

There are three levels

    autowrap
        |
    codegen
        |
    code printers

Autowrap uses codegen, and codegen uses the code printers. Autowrap does
everything:  it lets you go from SymPy expression to numerical function in the
same Python process in one step. codegen is actual code generation, i.e., to
compile and use later, or to include in some larger project.

The code printers translate the SymPy objects into actual code, like `abs(x)`
-> `fabs(x)` (for C).

In terms of potential optimizations, there is a lot that can be done at all
levels.

The code printers don't print optimal code in many cases. An example of this
is powers in C. `x**2` prints as `pow(x, 2)` instead of `x*x`. Other
optimizations (like mathematical simplifications) should happen before the
code printers.

`cse` is not applied anywhere in this chain. It ideally happen at the codegen
level, or somewhere above it.

At the autowrap level could go more knowledge of compiler flags, (autowrap
currently defers this knowledge to f2py). Autowrap isn't always the best for
every use-case, and the automatic summation can be annoying. Perhaps another
module that lives at the same level as autowrap, but interfaces more directly
with compiles (and maybe isn't intended directly for generating a Python
module) is in order.

autowrap is also annoying in that f2py itself tends to have issues.

# Other

## sympy.utilities.compilef

This is a weird little submodule. It seems to date back to 2008. It isn't
included in the online documentation, and I'm not sure if anyone uses it. It
uses ctypes and tcc to generate fast numerical functions. It's similar to
autowrap, except it seems to be mostly self-contained (it uses `lambdify` and
a 16 line heuristic function to generate the C code).

The module only works in Linux (I believe tcc itself only works on Linux), so
I was not able to test it.

It hasn't been updated at all since it was written (except for some code
cleanups). I have created a pull request to remove it
https://github.com/sympy/sympy/pull/10018.
