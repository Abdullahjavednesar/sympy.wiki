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
extension](http://pypi.python.org/pypi/numpydoc) is used. Here are some of the
section titles that the extension supports in docstrings (but are not mandatory
to use):

* Parameters
* See Also 
* Notes
* References
* Examples

Do not use unsupported section titles! Some parts of docstrings should use
alternative  formatting mechanisms (i.e. not underlining), for example
Deprecation warnings should use the _note_ Sphinx directive,

	.. note:: Deprecated in Sympy 0.7.1.

For more information on supported sections and other formatting options see [A guide to NumPy/SciPy
documentation](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt).

## TOCs and indexes

In tables of content (TOC), e.g. on the [documentation front
page](http://docs.sympy.org), modules (classes, functions) must be listed in alphabetical order.


