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

_Rubi_ will be an entirely new inclusion into SymPy. It utilizes a decision tree for pattern matching making things faster, more organised and easy to maintain. Although some work is in progress to include some rules to _SymPy_(```cos```, ```sinh``` and ```cosh``` rules see [PR #8036](https://github.com/sympy/sympy/pull/8036) initiated by [Ondřej Čertík](https://github.com/certik)).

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


The following summarizes the **advantages of storing mathematical knowledge in the form of a repository**
based on properly defined transformation rules:

- **Human and machine readable** - Since rules are defined using mathematical formulas rather than procedural
programming constructs, they express a self-contained mathematical fact that can be attractively
displayed in standard two-dimensional mathematical notation.

- **Able to show simplification steps** - The successive application of rules exactly corresponds to the steps
required to simplify an expression. Thus when a rule is applied, it can display itself in standard
mathematical notation as justification for the step, and then suspend further simplification so the
partially simplified result is returned.

- **Mechanical rule verification** - Since the right side of a properly defined rule is just a mathematical
expression, the rules validity can often be mechanically verified. For example, the right side of
integration rules can be differentiated to see if they equal the integrand on the left.

- **Facilitates program development** - The fact that properly defined rules are inherently self-contained
and free of side-effects makes it easy to test the effect on the system of selectively adding, modifying
or deleting rules. Although collections of rules may be highly recursive, each individual rule must
be able to stand on its own, thus making it possible to test it on examples before adding it to the
collection.

- **Platform independent** - Since properly defined transformation rules consists only of mathematical
expressions and pattern matching specifications, the translation of rules from the syntax of one
computer algebra system to another is relatively straight-forward.

- **White box transparency** - For the most part, computer algebra systems appear as mysterious black
boxes to users with little or no explanation given as to how results are obtained. However, if the
source file of rules on which a CAS is based were included with the system, it becomes a transparent
white box, making it possible for users to modify existing rules and even add new ones.

## The Plan

**Note** - This is a basic plan which I propose according to the discussions in [#12233](https://github.com/sympy/sympy/issues/12233), [#7748](https://github.com/sympy/sympy/issues/7748) and [#7749](https://github.com/sympy/sympy/issues/7749), but may vary as my mentors suggest.
The important structure of planning out this project includes:
- An efficient _Pattern Matching Technique_ and _Transformation Rules_, this would be the engine of Rubi, better the Pattern Matcher better is the performance.

- Implementing almost 6000 rules into _**SymPy**_ from _**Rubi 4.10**_, using the Pattern Matcher the given integrand's expression is broken into subexpression and traversing through the Matching tree **a rule** is concluded else **no output** is derived. Once into a rule the respected output is presented.

# New Pattern Matching

## Overview

Currently, the are two algorithms providing pattern matching in SymPy, the ```.match( )``` provided by SymPy's core and the unify module. ```.match( )``` is mathematically aware, while the unification module provides a structural matching.

In the unification module there is no distinction between expression and pattern, there are just two expressions and wildcards can be placed in both of them. Unification provides a substitution for the wildcards such as the two expressions become the same, while in ordinary pattern matching wildcards can be only in the pattern, not in the expression.

In both modules of _**SymPy**_, the matching acts on the whole expression, not on subexpressions. **_Wolfram Mathematica_** has a powerful matching and term rewriting system, which acts on expression trees by matching subtrees of expressions.

**Drawbacks of current Pattern Matcher** - The current Pattern Matching  algorithm is not powerful enough and fail very often, some instances of failure are:

```
In [1]: b = Wild('b',exclude=[x])

In [2]: m = Wild('m',exclude=[x])

In [3]: expr = (4*x)**2

In [4]: expr.match((b*x)**m)
```
expected output: ```{b_: 4, m_: 2}``` got ```None```

```
In [78]: a=Wild('a')

In [79]: b=Wild('b')

In [80]: m=Wild('m')

In [81]: p=Wild('p')

In [82]: expr = ((q*log(y))/5)**2

In [83]: expr.match((((b*a)/m))**p)
Out[83]: {m_: log(y)**(-2), p_: 1, a_: 1/25, b_: q**2}
```
expected a simpler output: ```{m_: 5, p_: 2, a_: log(y), b_: q}```

The New Pattern Matcher is expected to overcome such flaws.
## Basic Idea

The idea here is to use an if-then-else tree for pattern matching which would be more robust and fast, a new pattern matching is to provide matching on subtrees, enabling more options to be available on wildcards (such as optionality, types allowed to be matched, assumptions on wildcard, filtering conditions, information on whether it has to be a node or a subset of a node's children). Benefits of using a tree:

- It can match the wildcards to subtree in the expression.
- Extract expressions an and apply transformation to arrive at the correct match.

## Wildcard objects

Create wildcard objects such as

* WildNode ==> matches a tree node.
* WildSequence ==> matches a tuple of node siblings.

For example
```
>>> wn1 = WildNode('wn1')
>>> wn2 = WildNode('wn2')
>>> ws = WildSequence('ws')
>>> match(f(x, y, z), wn1(x, y, wn2))
{wn1: f(x, y, z), wn2: z}
>>> match(f(x, y, z), f(ws, wn1))
{ws: (x, y), wn1: z}
>>> match(f(x, y, z), ws)
{ws: f(x, y, z)}
>>> match(f(x, g(y, z), w), g(ws))
{ws: (y, z)}
```

Example: replace all occurrences of `w_*conjugate(w_)` by `abs(w_)**2`

```
>>> replace(sin(u*conjugate(u))+exp(a+z*o*conjugate(o)), {wn1*conjugate(wn1): abs(wn1)**2})
sin(abs(u)**2) + exp(a+z*abs(o)**2)
```
WildNode just matches a single node, not a sequence:
```
>>> replace(u*o*conjugate(u*o), {wn1*conjugate(wn1): abs(wn1)**2})
u*o*conjugate(u*o)
```
WildSequence would work in this case:

```
>>> replace(u*o*conjugate(u*o), {ws*conjugate(ws): abs(ws)**2})
abs(u*o)**2
```

### Multiple patterns

A list of pattern could be provided:

```
>>> match(f(x), [f(wn1), wn2(wn1)])
{wn1: x}
>>> match(g(x), [f(wn1), wn2(wn1)])
{wn1: x, wn2: g(x)}
```

### Or conditions

Proposal: `PatternOr` function, creates many possible matching patterns, splitting the pattern at the node it is found:

```
>>> match(f(x), [PatternOr(f(wn1), g(wn1))])
{wn1: x}
```

### Optional wilds

Wilds that need to be matched:

```
>>> match(f(x), f(wn1, wn2), optional=(wn2,))
{wn1: x, wn2: None}
```

### Default values for unmatched wilds

```
>>> match(f(x), f(wn1, wn2), default={wn2: S.Zero})
{wn1: x, wn2: 0}
```

### Type wilds can match

TODO: decide how to distinguish subtypes and exact type matches.

```
>>> match(f(x), wn1, typeis={wn1: Function})
{wn1: f(x)}
>>> match(f(x), wn1, typeis={wn1: Symbol})
{wn1: x}
```

### Pattern dispatch

Using decorators to define a function `f` to be dispatched according to pattern matching rules:

```
@patterndispatch(g(wn1))
def f(expr, matches):
    ...

@patterndispatch(wn1)
def f(expr, matches):
    ...
```

So
```
>>> f(g(x))  # calls first function, with expr=g(x) and matches={wn1: x}
>>> f(3)     # calls second function, with expr=3 and matches={wn1: 3}
```

## Some examples from Mathics

Mathics is an open-source clone of Mathematica (Mathics is GPL, unfortunately). In any case, Mathics implements the rewrite capabilities and predicate dispatch of Mathematica.

Mathics' code is open source and available on github for review: https://github.com/poeschko/mathics

Unfortunately, being GPL, it's code cannot be copied into SymPy, it has to be rewritten from scratch.

### Predicate dispatch

By `predicate dispatch` it is meant a `pattern dispatch` endowed of conditions.

Predicate dispatch example:
```
In[1]:= f[x_] = 1
Out[1]= 1

In[2]:= f[x_Integer] = 2
Out[2]= 2

In[3]:= f[x_Integer] = 3 /; x> 5
Out[3]= 3 /; x > 5

In[4]:= Definition[f]
Out[4]= f[x_Integer] /; x > 5 = 3
        
        f[x_Integer] = 2
        
        f[x_] = 1
```

Here, `f` has been defined three times. In the definition of `f`, the matching set is sorted to allow more specialized matches to have priority over less specialized ones.

It is possible to see how this dispatching selects the correct function:
```
In[8]:= f[3/2]
Out[8]= 1

In[9]:= f[2]
Out[9]= 2

In[10]:= f[7]
Out[10]= 3
```

#### Mathematica documentation

Mathematica stores information about predicate dispatching in a list, which can be retrieved by the `DownValues` command:

http://reference.wolfram.com/mathematica/ref/DownValues.html

Technically, one could use a more advanced data structure to store pattern expressions in order to have a more efficient predicate dispatching mechanism, like Tries or DAGs, but a simple list would be a good start.

Other information about the definition mechanism in Mathematica:

http://reference.wolfram.com/mathematica/tutorial/ManipulatingValueLists.html

How the ordering of definitions works in Mathematica:

http://reference.wolfram.com/mathematica/tutorial/TheOrderingOfDefinitions.html

The point is, the set of all possible predicate dispatches is a partially ordered set, i.e. for some pairs there is a clearly defined order of priority, for other pairs there is none. In case of ambiguities there can be various solutions, such as either using the first or last defined pattern, or raising an error when calling an ambiguous pattern.

#### Predicate dispatching ambiguities

An example of ambiguous definition:
```
In[11]:= g[x_, y_Integer] = 1
Out[11]= 1

In[12]:= g[x_Integer, y_] = 2
Out[12]= 2
```

how it is evaluated:
```
In[13]:= g[3/2, 1]
Out[13]= 1

In[14]:= g[1, 3/2]
Out[14]= 2
```

This case is ambiguous, it is set to the last definition:
```
In[15]:= g[1, 1]
Out[15]= 2
```

In general, it is better to raise an exception when trying to call a function with an ambiguous dispatch.

### Orderless attribute

Note the attribute `orderless`, which is used to mark the expression heads as having orderless parameters. Some matching examples:
```
In[5]:= f[a, b] /. f[b, a] -> {{a}, {b}}
Out[5]= f[a, b]

In[6]:= SetAttributes[f, Orderless]

In[7]:= f[a, b] /. f[b, a] -> {{a}, {b}}
Out[7]= {{a}, {b}}
```
Input number `5` has not been muched, because `f[a, b] != f[b, a]`. In input number `7`, `f` has been marked as `Orderless`, so that `f[a, b] == f[b, a]`. The orderless attribute is a bit a problem for SymPy, as the operator's orderlessness may depend on the parameter types. Wolfram Mathematica uses, for example, two distinct operators to denote multiplication and matrix multiplication, and the matrix multiplication is clearly not orderless. SymPy uses the same operator for both (`*`), so the match is more complicated.

### Orderless and SymPy

There is a problem in porting Mathematica's pattern matching into SymPy, as SymPy's `Mul` objects distinguishes between commutative and non-commutative arguments. In Mathematica either all arguments are commutative or none. Mathematica has a distinct product operator for matrices, the `Dot` or `.`, while ordinary product is `Times`. Consider:

```
In[1]:= Attributes[Dot]
Out[1]= {Flat, OneIdentity, Protected}

In[2]:= Attributes[Times]
Out[2]= {Flat, Listable, NumericFunction, OneIdentity, Orderless, Protected}
```

`Dot` does not have the `Orderless` attribute. One way to deal with this would be to assign an equivalent of Mathematica's attributes to the node and its children types. Otherwise the matcher should be able to distinguish between commutative and non-commutative arguments when constructing subsets and subranges.

### Subsets and subranges

In Mathics there is support to generate subsets and subranges lazily, as found in:

https://github.com/poeschko/Mathics/blob/master/mathics/core/util.py

Unfortunately this is GPL-licensed. In calculating subsets, it emerges the problem of commutative/noncommutative arguments, the subset generator should take care of which elements cannot commute and respect their order.

### Typed patterns

In SymPy patterns nodes a classes. This is more complicated with respect to Mathematica, as there are issues with class inheritance. A subclass shall match its parent, but in case its parent's constructor accepts different parameters, strange things may happen. Consider the example:

```
class A(Basic):
    def __new__(cls, a):
        return Basic.__new__(cls, a)

class B(A):
    def __new__(cls):
        return Basic.__new__(cls)
```
What would happen if `B()` has to match `A(2)`, or vice versa?

# Implementing Rubi Rules

all the rules and categories
 good collection of tests
 work is to just present the correct output once the expression type is obtained

Things that we need:

- #7748
- Q.free_of(a, x)
- Q.is_positive(4*b*c-a)
- Q.is_integer(n)
