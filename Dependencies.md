_Please add to this page all the optional dependencies for SymPy (not development dependencies).  See [issue 2160](http://code.google.com/p/sympy/issues/detail?id=2160)_

Dependencies
------------

One of the fundamental design decisions behind SymPy is that it should not have any external dependencies besides Python to install.  Therefore, the only real "dependency" of SymPy is an installation of Python 2.4, 2.5, 2.6, or 2.7 (note that Python 2.4 support is deprecated and will no longer work in the next release).

However, there are several packages that are not required to use SymPy, but that will enhance SymPy if they are installed.  These packages are:

- IPython (http://ipython.scipy.org/moin/).  IPython is a third party Python interactive shell that has many more features over the built-in Python interactive shell, such as tab-completetion and [what other important features should I mention here?].  If IPython is installed, isympy will automatically use it.  Otherwise, it will fall back to the regular Python interactive shell.  You can override this behavior by setting the -c option to isympy, like `isympy -c python`.

- gmpy (http://code.google.com/p/gmpy/). gmpy is a Python wrapper around the GNU Multiple Precision Arithmetic Library (GMP). If gmpy is installed, it may make certain operations in SymPy faster, because it will use gmpy as the ground type instead of the built-in Python ground types.  If gmpy is not installed, it will fall back to the default Python ground types.  You can override this behavior by setting the SYMPY_GROUND_TYPES environment variable, such as `SYMPY_GROUND_TYPES=python isympy`. [Note: this should be an option to isympy!]

- Cython. [What exactly is the situation with Cython?] Cython is a compiler which compiles Python-like code files to C code. Still, Cython is not a Python to C translator. That is, it doesn't take your full program and "turns it into C" -- rather, the result makes full use of the Python runtime environment. A way of looking at it may be that your code is still Python in that it runs within the Python runtime environment, but rather than compiling to interpreted Python bytecode one compiles to native machine code (but with the addition of extra syntax for easy embedding of faster C-like code). If cython is installed then some parts of sympy's code with be compiled to C and sympy will run faster.

- Numpy. [Ditto] NumPy is the fundamental package needed for scientific computing with Python. It contains among other things:

 * a powerful N-dimensional array object
 *  sophisticated (broadcasting) functions
 * tools for integrating C/C++ and Fortran code
 * useful linear algebra, Fourier transform, and random number capabilities.
Besides its obvious scientific uses, NumPy can also be used as an efficient multi-dimensional container of generic data. Arbitrary data-types can be defined. This allows NumPy to seamlessly and speedily integrate with a wide variety of databases.

- Scipy. [Ditto] SciPy is open-source software for mathematics, science, and engineering. It is also the name of a very popular conference on scientific programming with Python. The SciPy library depends on NumPy, which provides convenient and fast N-dimensional array manipulation. The SciPy library is built to work with NumPy arrays, and provides many user-friendly and efficient numerical routines such as routines for numerical integration and optimization. Together, they run on all popular operating systems, are quick to install, and are free of charge.

- [Code generation dependencies?] 
Currently, SymPy core has around 13000 lines of code (including extensive comments and docstrings) and its capabilities   include:
  * basic arithmetics *,/,+,-,**
  * basic simplification (like a*b*b + 2*b*a*b -> 3*a*b^2)
  * expansion (like (a+b)^2 -> a^2 + 2*a*b + b^2)
  * functions (exp, ln, ...)
  * complex numbers (like exp(I*x).expand(complex=True) -> cos(x)+I*sin(x))
  * differentiation
  * taylor (laurent) series
  * substitution (like x -> ln(x), or sin -> cos)
  * arbitrary precision integers, rationals and floats
  * noncommutative symbols
  * pattern matching 

Then there are SymPy modules (73000 lines including documentation) for these tasks:
  * more functions (sin, cos, tan, atan, asin, acos, factorial, zeta, legendre)
  * limits (like limit(x*log(x), x, 0) -> 0)
  * integration using extended Risch-Norman heuristic
  * polynomials (division, gcd, square free decomposition, groebner bases, factorization)
  * solvers (algebraic, difference and differential equations, and systems of equations)
  * symbolic matrices (determinants, LU decomposition...)
  * Pauli and Dirac algebra
  * geometry module
  * plotting (2D and 3D) 

  
There are extensive tests (15000 lines in 142 files) for every single feature in SymPy.

- [Other dependencies?]
If you want SymPy to be available globally, you can install it using ./setup.py install. SymPy is available in major Linux distributions, so you can install it also using package manager of your distribution (for example in Ubuntu install python-sympy and in Gentoo install dev-python/sympy). Note that distributions often contain very outdated versions of packages, so make sure you don’t install some ancient version of SymPy on your system.

By default, SymPy doesn’t have any dependencies besides Python. The following version of Python are supported: 2.5, 2.6, 2.7. Version 2.4 was originally supported but was dropped in SymPy 0.7.1. Support for Python 3.2+ will be added in version 0.7.2 (use git version for now). Version 0.7.2 will also support PyPy 1.6+. If you use Jython, IronPython or other interpreter, you may find out SymPy not working properly (Jython) or not importing at all (IronPython).

Certain SymPy’s modules may require additional dependencies to provide more features or improve speed of computations. For example, sympy.polys and sympy.mpmath can take advantage of gmpy library to radically improve speed of otherwise pure Python library. If gmpy is not available, those modules fall back automatically to pure Python implementation of arithmetic routines. 


Note that mpmath and pyglet, our floating point and plotting libraries respectively, are included with SymPy, so it is unnecessary to install them.  Indeed, SymPy will always use the version of mpmath or pyglet that comes with SymPy, even if a newer version is installed in the system.  This is done for compatibility reasons.