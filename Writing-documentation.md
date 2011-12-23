_Note: This document is a draft._

## General

Sympy documentation found at [docs.sympy.org](http://docs.sympy.org) is
generated from docstrings in the source code  and dedicated files in `/doc/src`
directory. Both are written in
[reStructuredText](http://docutils.sourceforge.net/rst.html) format extended by
[Sphinx](http://sphinx.pocoo.org/). Sphinx is also used to compile documentation
to various formats (e.g. html, latex,...).

## Docstrings

Docstrings should follow [PEP 257 - Docstring
conventions](http://www.python.org/dev/peps/pep-0257/) and [PEP 287 -
reStructuredText docstring format](http://www.python.org/dev/peps/pep-0287/). In
order to make section underlining work nicely in docstrings,  [numpydoc Sphinx
extension](http://pypi.python.org/pypi/numpydoc) is used. Sympy docstring also _more or less_ conform to the rules of the **[Numpy/Scipy docstring standard](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt)**. _More or less_ means that you should use only constructs supported by the standard (e.g. use only supported sections, respect section order,...), but on the other hand you don't have to comply with all the requirements (you don't have to use all the sections that the standard requires,...).

###Notes

* Function and method docstrings can be made up of the following sections (order matters):

  1. Short summary
  2. Deprecation warning
  3. Extended summary
  4. Parameters
  5. Returns
  6. Other parameters
  7. Raises
  8. See Also 
  9. Notes
  10. References
  11. Examples

  Do not use unsupported sections! 

  For more details see **[A guide to NumPy/SciPy
  documentation](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt)**. There is also 
  a guide to documenting classes and modules on the same page.

  * Not all sections start with underlined section header. _Summary_ and _Extended summary_ sections don't use any additional formatting mechanism, while the _Deprecation warning_ section uses just _note_ Sphinx directive,
```
	.. note:: Deprecated in Sympy 0.7.1.
```
  * Don't use sections that are not necessary. Avoid cluttered docstrings. Sometimes extra sections will just obfuscate the docstring and make function harder to understand.
  * For section underlining use equals sign, `=======`.

### Examples

`prime`'s docstring is an example of a well formatted docstring.

```python
"""Return the nth prime. 

Primes are indexed as prime(1) = 2, prime(2) = 3, etc.... The nth prime is
approximately n*log(n) and can never be larger than 2**n.

See Also
========
sympy.ntheory.primetest.isprime, primerange, primepi

References
==========
.. [1] http://primes.utm.edu/glossary/xpage/BertrandsPostulate.html

Examples
========
>>> from sympy import prime
>>> prime(10)
29
>>> prime(1)
2

"""
```
###Notes about See Also section
Note that in the See Also section, `isprime` is referenced by absolute path while `primerange` and `primepi` just by their names. The reason for this is that the later two functions and `prime` are all in the same file (`sympy/ntheory/generate.py`) and they are all imported relative to that file in `doc/src/modules/ntheory.txt`. On the other hand, `isprime` is from `sympy/ntheory/primetest.py` and is imported relative to `sympy.ntheory.primetest`. Relative imports in `ntheory.txt` are achieved with `.. module::` directive.

## TOCs and indexes

In tables of content (TOC), e.g. on the [documentation front
page](http://docs.sympy.org), modules (classes, functions) must be listed in alphabetical order.


