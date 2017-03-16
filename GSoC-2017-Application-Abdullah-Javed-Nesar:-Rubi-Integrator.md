# About Me
Basic Information
------
**Name**: Abdullah Javed Nesar  
**University**: Indian Institute of Technology, Kharagpur   
**Email**: abduljaved1994@gmail.com  
**Github/IRC** : [Abdullahjavednesar](https://github.com/Abdullahjavednesar)  
**Blog** : #TODO  
**Time Zone** : IST (UTC + 5:30)

Personal Background
------

I am Abdullah Javed Nesar, a third year undergraduate student at IIT Kharagpur, India.  I'm pursuing a degree in Mining Engineering. I have taken courses on Probability and Statistics, Advanced Engineering Mathematics, Operation Research, Mechanics of Materials, Programming and Data Structures and Solid Mechanics.

Programming Details
-------
I have recently switched on to Ubuntu 15.10 from window 8.1 with Sublime Text 3 as my primary editor. I like Sublime Text 3 because of its simplicity, user-friendly GUI and other cool features.

I was introduced to Object Oriented Programming at an early age and I have been coding for more than 7 years now. I started coding in Java and then followed it up with C. I've been introduced to Python in the recent past and it makes thing more simpler and short. Features in Python help me focus more on the algorithms an its implementation. There are a number of things that makes coding in Python more easy and versatile. Many open source Standard libraries in Python adds on to its simplicity. PEP 008, which emphasizes on coding style in Python.

I am familiar with using Git version control system and Github. I have been using them for a long time now and learnt them through practice and in case I get stuck, I read more about it at Stack Overflow, and come up with a solution. I am familiar with SymPy's workflow and have set my development environment.

Contributions to SymPy
-------
I started contributing to SymPy in early November 2016 by solving Easy-to-Fix bugs and here is a list of all my contributions so far in chronological order:

- (**Closed**) `Improved computation of matrix power to integer #11808` [#11808](https://github.com/sympy/sympy/pull/11808)
I couldn't successfully finish this (due to my semester exams) so was later continued and **merged** in [#11874](https://github.com/sympy/sympy/pull/11874) `Increase performance of matrix power for 2-dim matrices #11874`. This was my first experience in SymPy, although I couldn't completely fix it but, I learnt a lot.

- (**Merged**) `Function gamma pprint issue fix #11919` [#11919](https://github.com/sympy/sympy/pull/11919)

- (**Merged**) `Matrix hstack/vstack improved  #11951` [#11951](https://github.com/sympy/sympy/pull/11951)

- (**Merged**) `Q.prime returns None, Integer x Integer can be Prime #11952 ` [#11952](https://github.com/sympy/sympy/pull/11952)

- (**Open**) `Derivative is_real if Function is_real #12041 ` [#12041](https://github.com/sympy/sympy/pull/12041)

- (**Merged**) `Fixes code quality in tests_sums_products.py #12061 ` [#12061](https://github.com/sympy/sympy/pull/12061)

- (**Merged**) `Improve singular matrix power performance #12099 ` [#12099](https://github.com/sympy/sympy/pull/12099)

- (**Merged**) `Fixes a Typo #12138` [#12138](https://github.com/sympy/sympy/pull/12138)

- (**Merged**) `Fixes typos in holonomic.py, singularityfunction.py and diophantine.py #12184` [#12184](https://github.com/sympy/sympy/pull/12184)

- (**Merged**) `Minor spellchecks in finite_diff.py #12244` [#12244](https://github.com/sympy/sympy/pull/12244)

# The Project
Overview
-----
**Sympy** is a pure python library which aims to provide a full featured **Computer Algebra System** **(CAS)**. Presently there are a number of algorithms that handles integration:

- **sympy.integrals.risch.risch_integrate()** - Uses Risch algorithm works for transcendental equations with exp() and log(). 

- **sympy.integrals.manualintegrate.manualintegrate()** - Similar to manual integration (i.e., as done by hand). Algorithm for manualintegrate is similar to Rubi, it also does pattern matching against some rules. 

- **sympy.integrals.trigonometry.trigintegrate()** - Integrates trigonometric functions. Also uses pattern matching. 

- **sympy.integrals.rationaltools.ratint()** - Integrates rational functions. 

- **sympy.integrals.meijerint.meijerg_definite()** and **sympy.integrals.meijerint.meijerg_indefinite()** - Integration using the Meijer G algorithm (roughly, by translating the integral to a Meijer G-function, integrating, then translating back). 

- **sympy.integrals.heurisch.heurisch()** - The heuristic Risch algorithm. It can be very slow (sometimes hanging the integrator), but there are cases where only it can produce an answer. 

_Rubi_ will be an entirely new inclusion into SymPy. It utilizes a decision tree for pattern matching making things faster, more organised and easy to maintain.   

### Advantages of a rule based system

A rule based system is aware of the possible cases and hence handles it accordingly. Here are examples how Rubi helps making expressions more simpler, symmetric and hence machine and human friendly taking advantage of its general rules. 

- <a href="https://www.codecogs.com/eqnedit.php?latex=\fn_jvn&space;\large&space;\large&space;\large&space;\int&space;\frac{(\sqrt{1&space;&plus;&space;x}&space;&plus;&space;\sqrt{1&space;-&space;x})^{}2}{}x&space;\mathrm{\:dx}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\fn_jvn&space;\large&space;\large&space;\large&space;\int&space;\frac{(\sqrt{1&space;&plus;&space;x}&space;&plus;&space;\sqrt{1&space;-&space;x})^{}2}{}x&space;\mathrm{\:dx}" title="\large \large \large \int \frac{(\sqrt{1 + x} + \sqrt{1 - x})^{}2}{}x \mathrm{\:dx}" /></a>

This is the output we get in Rubi.  

<a href="https://www.codecogs.com/eqnedit.php?latex=\fn_jvn&space;\large&space;\large&space;\Rightarrow&space;2&space;\sqrt{&space;1&space;-&space;x^2}&space;-&space;2&space;atanh&space;\sqrt{&space;1&space;-&space;x^2}&space;&plus;&space;2&space;\log&space;x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\fn_jvn&space;\large&space;\large&space;\Rightarrow&space;2&space;\sqrt{&space;1&space;-&space;x^2}&space;-&space;2&space;atanh&space;\sqrt{&space;1&space;-&space;x^2}&space;&plus;&space;2&space;\log&space;x" title="\large \large \Rightarrow 2 \sqrt{ 1 - x^2} - 2 atanh \sqrt{ 1 - x^2} + 2 \log x" /></a>

Output here is simplified and consists of just three terms, where as other CASs like, Mathematica and Maple provide more sophisticated outputs which are not simplified. 

- <a href="https://www.codecogs.com/eqnedit.php?latex=\fn_jvn&space;\large&space;\int&space;(x^n)&space;^\frac{-1}{n}\mathrm{dx},\:&space;for&space;\:n=3" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\fn_jvn&space;\large&space;\int&space;(x^n)&space;^\frac{-1}{n}\mathrm{dx},\:&space;for&space;\:n=3" title="\large \int (x^n) ^\frac{-1}{n}\mathrm{dx},\: for \:n=3" /></a>

Rubi handles this taking advantage of its general rule.

<a href="https://www.codecogs.com/eqnedit.php?latex=\fn_jvn&space;\large&space;\Rightarrow&space;\frac{x\log&space;x}{&space;(x^3)&space;^\frac{1}{3}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\fn_jvn&space;\large&space;\Rightarrow&space;\frac{x\log&space;x}{&space;(x^3)&space;^\frac{1}{3}}" title="\large \Rightarrow \frac{x\log x}{ (x^3) ^\frac{1}{3}}" /></a>

Maple ends up with a wrong result.

<a href="https://www.codecogs.com/eqnedit.php?latex=\fn_jvn&space;\large&space;\Rightarrow&space;\log&space;x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\fn_jvn&space;\large&space;\Rightarrow&space;\log&space;x" title="\large \Rightarrow \log x" /></a>

Motivation
-----

- The rules applying is very robust and fast due to the fast pattern matching and rule applying feature, so it should always be tried first, only if the rules can't do it, then the general algorithms should be used. Later it can be extended by adding more rules (which would be an easy task). Hence, it might actually solve all the integrals eventually. The time consumed in Rubi is basically the time of matching the given expression with the known expression and its transformation, rule application takes almost no time.

- The result of Rubi are expressions that are simpler and more canonical/symmetric (as in the example above).

- The integration algorithm doesn't work like a black box, but rather a set of well defined rules are used, that can be independently verified , even automatically by differentiating the right hand side and comparing.

- Step by step solution can be shown (great for teaching and debugging)


The Plan
-----
