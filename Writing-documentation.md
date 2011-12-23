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
extension](http://pypi.python.org/pypi/numpydoc) is used. Function and method docstrings can be made up of the following sections (order matters):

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

For more information on supported sections and other formatting options see **[A guide to NumPy/SciPy
documentation](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt)**.

A few tips:

* Do not use unsupported sections! 
* Not all sections start with underlined section header. _Summary_ and _Extended summary_ sections don't use any additional formatting mechanism, while the _Deprecation warning_ section uses just _note_ Sphinx directive,

	.. note:: Deprecated in Sympy 0.7.1.

* Don't use sections that are not necessary. Avoid cluttered docstrings. Sometimes extra sections will just obfuscate the docstring and make function harder to understand.

## TOCs and indexes

In tables of content (TOC), e.g. on the [documentation front
page](http://docs.sympy.org), modules (classes, functions) must be listed in alphabetical order.


