## Basic Information
***_Name:_*** Aaditya M Nair

***_E-Mail_:*** aadityanair6494@gmail.com

***_University:_*** [International Institute of Information Technology, Hyderabad](http://iiit.ac.in/)

***_Github:_*** [AadityaNair](https://github.com/AadityaNair)

## Personal Background
I am a 2nd Year undergraduate pursuing  Bachelor of Technology and MS _(By Research)_ in **Computer Science** at
International Institute of Information Technology, Hyderabad. During this time I have taken courses like
Mathematics-I (Set Theory, Combinatorics, Introductory Graph Theory), Mathematics-II(Basic Matrices and Determinants, Jacobians, Gaussian Elimination) and Mathematics-III(Probability Theory, Complex Algebra) as well as other computer oriented courses like Data Structures, Algorithms and Structured Software Analysis and Design

## Programming Experience
I work on a Fedora 21 machine. I prefer using VIM as my primary text-editor due to availability of Keyboard based
commands for almost everything and its general customizability and speed.

I have been programming for three years now. I began with C++/C and then moved on to NodeJS and Python. I switched to
Python as my primary language due to its general ease of Programming and understandability. It also has a highly evolved
documentation system that was very useful to me during the learning phase.

List / Dictionaries are my most favorite Python features. In SymPy, one of favorite features is transforms especially
Fourier Transforms. As a student of Signal Analysis this semester, this feature helped me in a lot of analysis.

## Contributions to SymPy
I started tinkering with SymPy around January, 2015 and I made my first contribution at the end of that month.
Since then I have been consistently contributing to and learning from the awesome community that is Sympy.

* ***_(Merged)_*** [Fixed incompatiblity with latest version of pyglet (1.2alpha1)](https://github.com/sympy/sympy/pull/8921)
* ***_(Merged)_*** [reduce -> functools.reduce / for loops](https://github.com/sympy/sympy/pull/8913)
* ***_(Under Review)_*** [Function unicode compatiblity](https://github.com/sympy/sympy/pull/8991)

# The Project

## _Brief Overview_

This project aims to completely replace SymPy's old assumptions system and replace it with a completely new one.
[Aaron Meurer](https://github.com/asmeurer) had already started some work on this direction. This project hopes to
extend and probably complete this work.

In essence, the new assumptions system will separate the symbols from the assumptions associated with it.

#### Old Assumptions:
```python
>>> x=Symbols('x', positive=True)
>>> x.is_positive
True
```

#### New Assumptions _(Partially Implemented)_:
```python
>>> x = Symbol('x')
>>> y = Symbol('y')

>>> facts = Q.positive(x) & Q.positive(y)
>>> ask(Q.positive(x), facts)
True
```

The present assumptions system creates a lot of bugs like [#8873](https://github.com/sympy/sympy/issues/8873) which are fixed through non-desirable hacks. The new system will provide a better and elegant solutions to them

## Plan of Execution
1. Start by removing old-assumptions from the `Symbol` class.

@moorepants: My guess is that removing the old assumptions is the last thing to do. In fact, it will have to happen in later releases to give a good long deprecation cycle.

2. Make a few core components ( `Add`, `Mul`, etc ) use the new assumptions system and test them. Expand gradually upwards from that.
 
3. The assumptions system has, in many places, missing or incomplete documentation. Mostly, I believe that not enough examples are provided in the doc-strings. These examples could be added to make the code more easily understandable.
 
## Timeline
+ **Week-1 -- Week-2**
    * Remove old-assumptions from `Symbol` class. Add tests for them.
    * Prepare `symbol` class to accept new assumptions.

+ **Week-3 -- Week-4**
    * Port some core functions ( `Add`, `Mul`, `Pow`, etc ) to use the new assumptions system.

+ **Week-5**
    * Extend `ask()` to accept expressions containing the above core functions.

+ **Week-6**
    * Catch-Up week.

+ **Week-7 -- Week-9**
    * Extend new assumptions to all core functions.

+ **Week-10**
    * Solve issues like [#8873](https://github.com/sympy/sympy/issues/8873) caused due to old assumptions.

+ **Week-11 -- On-wards**
    * Documentation and various bug-fixes.

## Other Commitments _(During GSoC)_

I will have my semester finals till 7th of May. After that I am to start a research project for my course.
This research is only intended as an introduction to the field and will only last at-most 8 weeks. Hence, during the research, I will be able to devote around 20 hours per week, after which I can contribute much more.