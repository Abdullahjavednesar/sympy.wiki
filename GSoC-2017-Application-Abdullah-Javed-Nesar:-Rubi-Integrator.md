# About Me
Basic Information
------
**Name**: Abdullah Javed Nesar
  
**University**: [Indian Institute of Technology, Kharagpur](http://www.iitkgp.ac.in/)
   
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

_Rubi_ will be an entirely new inclusion into SymPy. It utilizes a decision tree for pattern matching making things faster, more organised and easy to maintain. Although some work is in progress to include some rules to _SymPy_ ```cos```, ```sinh``` and ```cosh``` rules (see [PR #8036](https://github.com/sympy/sympy/pull/8036) initiated by [Ondřej Čertík](https://github.com/certik)).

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

The following summarizes the **advantages of storing mathematical knowledge in the form of a repository**
based on properly defined transformation rules:

- Human and machine readable. Since rules are defined using mathematical formulas rather than procedural
programming constructs, they express a self-contained mathematical fact that can be attractively
displayed in standard two-dimensional mathematical notation.

- Able to show simplification steps. The successive application of rules exactly corresponds to the steps
required to simplify an expression. Thus when a rule is applied, it can display itself in standard
mathematical notation as justification for the step, and then suspend further simplification so the
partially simplified result is returned.

- Mechanical rule verification. Since the right side of a properly defined rule is just a mathematical
expression, the rules validity can often be mechanically verified. For example, the right side of
integration rules can be differentiated to see if they equal the integrand on the left.

- Facilitates program development. The fact that properly defined rules are inherently self-contained
and free of side-effects makes it easy to test the effect on the system of selectively adding, modifying
or deleting rules. Although collections of rules may be highly recursive, each individual rule must
be able to stand on its own, thus making it possible to test it on examples before adding it to the
collection.

- Platform independent. Since properly defined transformation rules consists only of mathematical
expressions and pattern matching specifications, the translation of rules from the syntax of one
computer algebra system to another is relatively straight-forward.

- White box transparency. For the most part, computer algebra systems appear as mysterious black
boxes to users with little or no explanation given as to how results are obtained. However, if the
source file of rules on which a CAS is based were included with the system, it becomes a transparent
white box, making it possible for users to modify existing rules and even add new ones.

- Fosters community development. The open source nature of a rule-based repository of knowledge
would foster an active community of users. A website blog dedicated to a repository could provide
developers the ability to propose new rules and improvements to existing ones. Developers would
vie with one another to get credit for adding new rules to the repository. Others would shoot down
defective ones. Thus the system would grow and evolve in Darwinian fashion much the same way
Wikipedia does.

- An active repository. Encyclopedias and reference manuals, even on-line ones, are inherently passive
repositories in the sense that users have to find the knowledge required to solve a given problem, and
then manually apply it. However, given a problem a rule-based repository actively finds and applies
the knowledge required to solve it. Thus the knowledge in such repositories is in a much more useful
form.

Motivation
-----

- The rules applying is very robust and fast due to the fast pattern matching and rule applying feature, so it should always be tried first, only if the rules can't do it, then the general algorithms should be used. Later it can be extended by adding more rules (which would be an easy task). Hence, it might actually solve all the integrals eventually. The time consumed in Rubi is basically the time of matching the given expression with the known expression and its transformation, rule application takes almost no time.

- The result of Rubi are expressions that are simpler and more canonical/symmetric (as in the example above).

- The integration algorithm doesn't work like a black box, but rather a set of well defined rules are used, that can be independently verified , even automatically by differentiating the right hand side and comparing.

- Step by step solution can be shown (great for teaching and debugging)

The Plan
-----

**Note** - This is a basic plan which I propose according the discussions in [#12233](https://github.com/sympy/sympy/issues/12233), [#7748](https://github.com/sympy/sympy/issues/7748) and [#7749](https://github.com/sympy/sympy/issues/7749), but may vary as my mentors suggest.
The important structure of planning out this project includes:
- An efficient _Pattern Matching Technique_ and _Transformation Rules_, this would be the engine of Rubi, better the Pattern Matcher better is the performance.

- Implementing almost 6000 rules into _**SymPy**_ from _**Rubi 4.10**_, using the Pattern Matcher the given integrand's expression is broken into subexpression and traversing through the Matching tree **a rule** is concluded else **no output** is derived. Once into a rule the respected output is presented.
 

<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{150}&space;\fn_jvn&space;\mathrm{New\:&space;Pattern\:&space;Matching}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;\fn_jvn&space;\mathrm{New\:&space;Pattern\:&space;Matching}" title="\mathrm{New\: Pattern\: Matching}" /></a>
### Overview

Currently, the are two algorithms providing pattern matching in SymPy, the ```.match( )``` provided by SymPy's core and the unify module. ```.match( )``` is mathematically aware, while the unification module provides a structural matching.

In the unification module there is no distinction between expression and pattern, there are just two expressions and wildcards can be placed in both of them. Unification provides a substitution for the wildcards such as the two expressions become the same, while in ordinary pattern matching wildcards can be only in the pattern, not in the expression.

In both modules of _**SymPy**_, the matching acts on the whole expression, not on subexpressions. **_Wolfram Mathematica_** has a powerful matching and term rewriting system, which acts on expression trees by matching subtrees of expressions.

**Drawbacks of current Pattern Matcher** - The current Pattern Matching  algorithm is too weak and fail very often, some instances of failure are:
```
In [1]: q = Symbol('q')

In [2]: expr = ((3*5)/q)-5

In [3]: expr.match(((a*b)/q)-b)
Out[3]: {b_: 5 - 15/q}
```
expected output: ```{a_: 3, b_: 5}```

```
In [1]: b = Wild('b',exclude=[x])

In [2]: m = Wild('m',exclude=[x])

In [3]: expr = (4*x)**2

In [4]: expr.match((b*x)**m)
```
expected output: ```{b_: 4, m_: 2}``` got ```None```

The New Pattern Matcher is expected to overcome such flaws and and present the expected output.

<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{150}&space;\fn_jvn&space;\mathrm{Implementing\:&space;Rubi\:&space;Rules}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;\fn_jvn&space;\mathrm{Implementing\:&space;Rubi\:&space;Rules}" title="\mathrm{Implementing\: Rubi\: Rules}" /></a> 

all the rules and categories
 good collection of tests
 work is to just present the correct output once the expression type is obtained

Things that we need:

- #7748
- Q.free_of(a, x)
- Q.is_positive(4*b*c-a)
- Q.is_integer(n)
