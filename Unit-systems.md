_Note: this page is still in progress: the core of the module is still not finished, but it's a good time to begin to gather new ideas for the following. See the discussion on [google groups](https://groups.google.com/forum/?fromgroups#!topic/sympy/XbWxpKS6S94)._

Some articles speaking about the mathematical formulation of unit/dimension systems:
* [Page1952] [C. H. Page, _Classes of units in the SI_](http://ajp.aapt.org.rproxy.sc.univ-paris-diderot.fr/resource/1/ajpias/v20/i1/p1_s1). Am. J. of Phys. 20, 1 (1952): 1
* [Page1978] [C. H. Page, _Units and Dimensions in Physics_](http://ajp.aapt.org.rproxy.sc.univ-paris-diderot.fr/resource/1/ajpias/v46/i1/p78_s1). Am. J. of Phys. 46, 1 (1978): 78.
* [deBoer1979] [J. de Boer, _Group properties of quantities and units_](http://ajp.aapt.org.rproxy.sc.univ-paris-diderot.fr/resource/1/ajpias/v47/i9/p818_s1) Am. J. of Phys. 47, 9 (1979): 818.

Here follow several proposition to improve the unit module.

## Dimensional analysis

* Implement Buckingham Π theorem: find all adimensional quantities with n quantities and N base units.

## Units

* Add name to unit.
* Units with offset (like °C).
* Logarithmic units (dB, pH, bytes, etc.) : one has to take care to allow log in different basis (cf [deBoer1979]).
* Verify that function arg are dimensionless (there is care to take with angles, cf the papers above).

## Unit system

* After an operation, search if the resulting units is the power or the multiple of an unit of the current system.
* Extend to time system? (like hour/minutes/seconds) calendars?
* Add prefixed units in two ways: either give a list of prefixes and all units of the system will have these prefixes, or give a dict as (unit): (list of prefixes) to associates only some prefixes.

## Quantities

* When a quantity can be expressed in a simpler way with a "bigger" unit, do conversion; e.g 1200 m → 1.2 km. Add a global option to disable this automatic conversion (and other conversion).

## Misc

* Define sympy printing for the different objects (use the package siunitx for LaTeX).