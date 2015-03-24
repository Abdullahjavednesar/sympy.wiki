## Basic Information
***_Name:_*** Aaditya M Nair

***_E-Mail_:*** aadityanair6494@gmail.com

***_University:_*** [International Institute of Information Technology, Hyderabad](http://iiit.ac.in/)

***_Github:_*** [AadityaNair](https://github.com/AadityaNair)

## Personal Background
I am a 2nd Year undergraduate pursuing  Bachelor of Technology and MS _(By Research)_ in **Computer Science** at
International Institute of Information Technology, Hyderabad. During this time I have taken courses like

    1. Mathematics-I   (Set Theory, Combinatorics, Introductory Graph Theory)
    2. Mathematics-II  (Basic Matrices and Determinants, Jacobians, Gaussian Elimination)
    3. Mathematics-III (Probability Theory, Complex Algebra)
as well as other computer oriented courses like

    1. Data Structures
    2. Algorithms
    3. Structured Software Analysis and Design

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
* ***_(Under Review)_*** [Implement `is_prime` for `Pow` and `Mul` classes](https://github.com/sympy/sympy/pull/9186)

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
1. Develop helper functions to facilitate further development.
    + Add functions that convert a fact_name to corresponding property.
        ```python
        >>> as_property('real')
        Q.real
        >>> as_not_property('positive')
        ~Q.positive 
        ```
 
    + Add `getter` functions in `Q` to facilitate the above.

1. Update `ManagedProperties` class to use the new style assumptions.
    + This involves changing parts of code that used the old-style assumptions to new-style assumptions.
    + For example:
        
        _This:_
        ```python
        for k, v in cls.default_assumptions.items():
            setattr(cls, as_property(k), v)
        ```
 
        _Becomes:_
        ```python
        for k, v in cls.default_assumptions.items():
            if v == True:
                global_assumptions &= as_property(k)(self)
            else:
                global_assumptions &= as_not_property(k)(self)
        ``` 
1. Modify `ask()` to read the old-style assumptions. Change the `Symbol` class to use new-assumptions.
    
    _Presently:_
    ```python
    >>> ask(Q.real(Symbol('x', real=True)))
    None
    ```

    _After the project:_
    ```python
    >>> ask(Q.real(Symbol('x', real=True)))
    True
    ```
   + This involves directly updating the `global_assumptions`. when new `Symbol` is created.
 
       i.e. _when the following symbol is created:_
       ```python
       >>> x = Symbol('x', real=True)
       ```
  
       _the following call is made internally:_
       ```python
       global_assumptions &= Q.real(x)
       ``` 

   + All calls to `x.is_<attribute>` will be equivalent to `ask(Q.<attribute>(x), context=global_assumptions)`
  
  
2. Make a few core components ( `Add`, `Mul`, etc ) use the new assumptions system and test them.
   
   _Presently these classes use old assumptions:_
   ```python
   def _eval_is_imaginary(self):
        rv = _fuzzy_group(a.is_imaginary for a in self.args)
        if rv is False:
            return rv
        iargs = [a*S.ImaginaryUnit for a in self.args]
        r = _fuzzy_group(a.is_real for a in iargs)
        if r:
            s = self.func(*iargs, evaluate=False)
            return fuzzy_not(s.is_zero)
   ```

   _These will be more like:_
   ```python
   def _eval_is_imaginary(self):
        rv = _fuzzy_group(ask(Q.imaginary(a)) for a in self.args)
        if rv is False:
            return rv
        iargs = [a*S.ImaginaryUnit for a in self.args]
        r = _fuzzy_group(ask(Q.real(a)) for a in iargs)
        if r:
            s = self.func(*iargs, evaluate=False)
            return fuzzy_not(ask(Q.zero(s)))
   ``` 
4. Once those functions are tested. Update to new assumptions on other core operations (`sub`, `mod`, etc.).
 
3. The assumptions system has, in many places, missing or incomplete documentation. Mostly, I believe that not enough examples are provided in the doc-strings. These examples could be added to make the code more easily understandable.
 
## Timeline
+ **Week-1**
    * Develop helper functions.
    * Update `ManagedProperties` for new-style assumptions
+ **Week-2 -- Week-3**
    * Update `ask()` so that it reads the old-style assumptions from a `symbol`.
    * Prepare `symbol` class to accept new assumptions. Test them.

+ **Week-4 -- Week-5**
    * Port some core functions ( `Add`, `Mul`, `Pow`, etc ) to use the new assumptions system.

+ **Week-6**
    * Extend `ask()` to accept expressions containing the above core functions.

+ **Week-7**
    * Catch-Up week.

+ **Week-8 -- Week-9**
    * Extend new assumptions to all core functions.

+ **Week-10**
    * Solve issues like [#8873](https://github.com/sympy/sympy/issues/8873) caused due to old assumptions.

+ **Week-11 -- On-wards**
    * Documentation and various bug-fixes.

## Other Commitments _(During GSoC)_

I will have my semester finals till 7th of May. After that I am to start a research project for my course.
This research is only intended as an introduction to the field and will only last at-most 8 weeks. Hence, during the research, I will be able to devote around 35 hours per week, after which I can contribute much more.