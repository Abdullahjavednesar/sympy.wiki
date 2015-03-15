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

## Plan of Execution
1. Remove incompatibilities between the old and new assumptions. Presently, adding assumptions the new way doesn't affect the same change in the old ones. For e.g.
    ```python
    >>> x = Symbol('x', positive=True) #defined in old assumption system
    >>> ask(Q.positive(x)) # returns None in new assumptions system.
    ```
This project aims to correct that by adding a compatibility layer between the old and the new assumptions.

2. Since we ultimately want to shift to the new assumptions system. Make a few core components ( `symbol`, `Add`, `Mul`, etc ) use the new assumptions system and expand gradually.
 
3. Adding a set of features to the new assumptions so that defining assumptions for symbols is an easier task.
For e.g., if we were to define 3 different assumptions for 3 different variables, instead of, 
    ```python
    >>> facts  = Q.positive(x) & Q.real(x) & Q.commutative(x)
    >>> facts &= Q.positive(y) & Q.real(y) & Q.commutative(y)
    >>> facts &= Q.positive(z) & Q.real(z) & Q.commutative(z) 
    ```
    we could do something as
    ```python
    >>> factset =  Q.positive & Q.real & Q.commutative
    >>> facts=factset.apply(x, y, z)
    ```

4. The present assumptions system creates a lot of bugs like [#8873](https://github.com/sympy/sympy/issues/8873) which are fixed through non-desirable hacks. The new system will provide a better and elegant solutions to them.

5. The assumptions system has, in many places, missing or incomplete documentation. Mostly, I believe that not enough examples are provided in the doc-strings. These examples could be added to make the code more easily understandable.
 
## Timeline
+ **Week-1**
    * Extend `ask()` to recognize assumptions made in the old assumptions system.

+ **Week-2**
    * Make the old system access assumptions defined using the new assumptions system for a symbol.

+ **Week-3 -- Week-4**
    * Port some core functions ( `Add`, `Mul`, `Pow`, etc ) to use the new assumptions system.

+ **Week-5**
    * Extend `ask()` to accept expressions containing the above core functions.

+ **Week-6**
    * Catch-Up week.

+ **Week-7**
    * Extend new assumptions to all core functions.

+ **Week-8 -- Week-9**
    * Implement various features (like `factset`) for the assumptions.

+ **Week-10**
    * Solve issues like [#8873](https://github.com/sympy/sympy/issues/8873) caused due to old assumptions.

+ **Week-11 -- On-wards**
    * Documentation and various bug-fixes.

## Other Commitments _(During GSoC)_

I will have my semester finals till 7th of May. After that I am to start a research project for my course.
This research is only intended as an introduction to the field and will only last at-most 8 weeks. Hence, during the research, I will be able to devote around 20 hours per week, after which I can contribute much more.