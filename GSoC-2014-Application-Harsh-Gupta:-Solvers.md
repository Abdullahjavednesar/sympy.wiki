<!---
# Raw Text

All the parts seems to intertwined with each other. Sets will need solvers and
singularities to evaluate imageset. Solvers in turn returns a set. And
singularities in uses solvers to evaluate the result. But the things are not so
bad. For example to handle the result of any of the equation we can solve we
don't need to evaluate imageset.
I'll first implement the primitive algorithms which be able to work without
much support from other modules, then more complex things will be build upon
these implementations.

It appear the proposal is becoming too big. A lot of things are coming under
the clause if time permits. I'll not sure how big will be the three months of
the coding period. If I propose too much work I'll be putting myself under
undue stress to complete the work on myself, but not proposing enough work will
also be a problem.

Theres a lot I can explore and I want to explore, reading the Maximas solvers
code, implementing quintic equations, radical denesting but I don't how much
will be feasible.

We should put a page on our website showing how many of the Westner's Test we
pass. Or the Travis show the count, improvement and all.

-->

## About Me


### Username and Contact Information

**Name**            :   Harsh Gupta

**University**      :   [Indian Institute of Technology, Kharagpur](http://iitkgp.ac.in)

**email**           :   gupta.harsh96@gmail.com

**IRC Handle**      :   hargup

**github username** :   hargup




### Personal Background

Hello, I am Harsh Gupta I am a second year undergraduate student at IIT
Kharagpur, India pursing a degree in Mathematics and Computing.
I work on Ubuntu 12.04 LTS with vim as my primary text editor. I love vim it for it's power and flexibility.
I have been using python for around 2 years. ** Expand this section **

## Contributions to Sympy

I first tried to contribute in February 2013 and started working on Issue 3223
at [#1793](https://github.com/sympy/sympy/pull/1793) but abandoned the work
primarily due to lack of confidence and some other reason.

Then I started working again on Sympy in October-November 2013 and heres a list
of merged and unmerged contributions in chronological order:

* (**Merged**) `Integrals.transforms: Fix for issue 2486` [#2498](https://github.com/sympy/sympy/pull/2498)
Caught and raised an `IntegralTransformError` in case `hyperexpand` raised
a `NotImplementedError` in evaluation of Inverse Laplace Transform.

* (**Rejected**) `Evaluating limits when substituting an expression with infinity.`
[#2599](https://github.com/sympy/sympy/pull/2599)
this PR was unnecessary and was a result of misunderstanding of `subs` on my part,
but this PR lead to further fixes #2611 and #2649.

* (**Merged**) `Return infinity for factorial(infinity)` [#2611](https://github.com/sympy/sympy/pull/2611)

* (**Merged**) `Better docs for Subs.` [#2649](https://github.com/sympy/sympy/pull/2649)

* (**Rejected**) `Return NaN for tan and cot at infinity` [#2667](https://github.com/sympy/sympy/pull/2667)
`tan(oo)` and `cot(oo)` returns an evaluated object which sometimes leads to
wrong results like evaluating `limit(tan(x)/x, x, oo)` to zero. So I proposed
that we return NaN for `cot(oo)` and `tan(oo)` but a wrong fix should not be
an answer to wrong result.

* (**Closed**) `Implemented interval arithmetic.` [#2682](https://github.com/sympy/sympy/pull/2682)
The motivation was basically to provide infrastructure so that we can return `[-1, 1]` for things like
`sin(oo)`.
The work was almost complete but then we decided that general set
expressions will be more useful. [Matthew Rocklin](https://github.com/mrocklin)
is working on Set Expressions at [#2721](https://github.com/sympy/sympy/pull/2721)

* (**Merged**) `Fixed imageset for Interval` [#2723](https://github.com/sympy/sympy/pull/2723)
It was my longest running PR and it lead to a lot of discussion on finding singularities,
completeness of algorithms and on the robustness of solvers.

* (**Merged**) `Implemented inequation solver for continuous functions with finite number of solutions` [#2736](https://github.com/sympy/sympy/pull/2736)

* (**Merged**) `Add reference of module solvers.inequalities in documentation.` [#2746](https://github.com/sympy/sympy/pull/2746)


* (**Closed**) `Implemented function to find the points of discontinuities of an univariate real function.` [#2753](https://github.com/sympy/sympy/pull/2753)
This was moved to PR 2723

* (**Merged**) `bool, relational: added as_set method ` [#2781](https://github.com/sympy/sympy/pull/2781)

* (**Merged**) `Piecewise: added as_expr_set_pair property` [#2859](https://github.com/sympy/sympy/pull/2859)

* (**Closed**) `Simplifications for LambertW` [#2870](https://github.com/sympy/sympy/pull/2870) Closed for the need of better patch

* (**Unmerged**) `Added method for intersection for ImageSet` [#2904](https://github.com/sympy/pull/2904)

# The Project

## The Problem and Motivations

Solving equations and system of equations is crucial feature of a Computer
Algebra System. As mentioned in the ideas page we have reasonably powerful
solver.
It is a high priority issue in our bug tracker with a milestone for 8.0 release,
so the project the import for long term growth of sympy.
<!--
Write a Stronger Motivations section
-->


<!--
Symbolic solvers are of intrinsic value. Solvers are directly relevant to
- They are intrinsic value
- They can be used in plotting modules, finding the asymptotes and
  singularities.
- In calculus module; maxima/minima and other stuff
- Geometry module i.e., finding the intersection of two curves.
- Set module
-->

We have following major problems with solve:

1. We don't have a consistent output for various types of solutions

We need to return a lot of types of solutions consistently:
* single solution : ` x == 1`
* Multiple solutions: `x**2 == 1`
* No Solution: `x**2 + 1 == 0; x is real`
* Interval of solution: `floor(x) == 0`
* Infinitely many solutions: `sin(x) == 0`
* Multivariate functions with point solutions `x**2 + y**2 == 0`
* Multivariate functions with non point solution `x**2 + y**2 == 1`
* System of equations `x + y == 1 and x - y == 0`
* Relational `x > 0`
* And the most important case "We don't Know"

And currently we don't do it right.

2. Current solve isn't reliable enough. Currently it is not guaranteed that solve will
   return all the solutions. The equations it solves. Or at least we should know when
   it has not returned all the solutions. For example while evaluating imageset.


## The Plan


<!--
 We had a discussion on tackling this problem at [Action Plan for improving solvers. #2948](https://github.com/sympy/sympy/pull/2948)
 There had been a lot of discussion on handling this problem in this application
 period and in past.
-->


1. For the first issue I propose to return Set in cases we know the answer and
   returning unevaluated Solve object in case solvers fail to get an answer or
   cannot guarantee that it has found all the solutions.


   Though there was dissentment in past regarding returning set as a result of solve,
   there were no objection in the resent discussions.
   The reasons for set to be appropriate output for solve are:

   * Mathematically solving an equation means returning the set where the equation
     is true.
   * Sets are most generic and can consistently represent all type of solutions.
   * Our set theoretic modules are maturing, the imageset module can be easily used
     to represent both countably and uncountably infinite solutions.

   Set Theoretic capabilities we need to have
   - We don't have any complex sets yet. We need to implement them.
   - We have almost no capability of dealing with multidimensional sets, they
     need to implemented.
   - Sets need to get more powerful to deal with countable infinite sets. For
     example `imageset(x, x*pi, S.Intergers).intersect(Interval(0, 10))` needs to
     work. Some of these techniques are discussed in this draft by Richard Fateman
     http://www.cs.berkeley.edu/~fateman/papers/sets.pdf. After the implementation sympy should be able to:

       * tell about the equality of set {2*n | n in Natural}, {2*m| m in Naturals}
         and {2*k + 4| k in Intersection(Natural, Interval(-3, oo))}
       * tell that Union({2n + 1| n in Naturals},{2n | n in Naturals}) is same as
         Naturals
       * Intesection({2n + 1| n in Naturals},{2n | n in Naturals}) is EmptySet()
       * Finite sets can result from intersection of infinite sets.
   - Things like S.Intergers - S.Naturals also needs to work. We will probably have to
     implement a Set Difference class.
   - Better imageset evaluator, that will need a more reliable solve.
   - More general set to native type converters, they include Bool to Set and Set to Bool conversion
     for multidimentional sets and bools.

   It has also been suggested that we create a solution class for unevaluated.
   Maybe we just return a set here with boolean predicate.

2. To tackle this problem I did and audit of the current solvers at https://github.com/sympy/sympy/wiki/solvers. Unfortunately
   I couldn't complete the whole it.
   But the audit for univariate equations is complete, and hopefully I understand how
   it works. To summarize how it works,

   1. If the function is a polynomial, we use various polynomial solving
      algorithms implemented in the polynomials module.
   2. If the function is not a polynomial, we try to reduce it a polynomial with
      suitable generator. e.g., pure trigonometric equations are reduced to
      polynomial of tan.
   3. If the function is of form `f(x)*g(x)` then the overall solution is the
      union of the solution of `f(x)` and `g(x)`.
   4. Then we try to invert the function by various inversion, or try to recognize
      a lambert pattern.
   5. If it fails we force some assumption, to simplify the expression. e.g.,
      `log(f(x)) + log(g(x))` is combined to `log(f(x)*g(x))` assuming both `f(x)`
      and `g(x)` are positive. And the above steps are repeated.


   We have a possibility of loosing a solution:

   - if we get `f(x)*g(x)` in some intermediate stage and the solution of f(x) is known but the solution of g(x) is not know.
   - In simplification process where we force certain assumptions upon the
     expressions and variables for example while solving log(f(x)) + log(g(x)) we
     force the assumption that both f(x) and g(x) are positive and we loose
     solutions in other domain.
   - In case all the function is not injective and all the branches of the inverse
     function are not implemented. Ex: cos(x) == 0 is inverted to x == acos(0).
     for x in `[0, 2*pi]` and all other branches of inverse of cos are neglected.

   To make sure we don't lose a solution the code will have to written in such
   a way that it will be aware of unsafe branches.

   We will be refactoring the solvers horizontally across domains, i.e., Integers,
   Reals and Complexes. Then we will be breaking up them vertically across various
   types of functions; polynomials, pure trigonometric and hyperbolic equations,
   piecewise functions, transcendental equations, misc equations; multivariate polynomials.



## Execution

I plan to execute the project in three phases. After every phase we will have
something that can be directly merged into the code base.

### 1. Building the basic set infrastructure and unevaluated solve class

#### Unevaluated Solve Class

The solve function will return an unevaluated solve object in case
it is not sure that it has found all the solutions. The result will be an
unevaluated object even if we have some solutions.


An unevaluated solve class will be needed when sympy fails to find all the
solutions of the equation or cannot guarantee that it has found all the
solutions.

```

In[]: soln =  solve((cos(x) - a*x)*sin(x), x, input_set = S.Reals)

In[]: soln
Out[]: Solve((cos(x) - x)*sin(x), Reals())

In[]: soln.expr
Out[]: (cos(x) - a*x)*sin(x)

In[]: soln.know_solutions
Out[]: ImageSet(Lambda(c1, pi*c1), Integers())

In[]: soln.parameters
Out[]: {a}

In[]: soln.ind_vars
Out[]: {x}

In[]: soln.domain
Out[]: Reals()
```

For multivariate solvers
```
In[]: b = var('b', real=True)
In[]: soln =  solve((cos(x*y) - a*y*x)*sin(x*b)*sin(y), (x, y), input_set = S.Reals*S.Reals)

In[]: soln.know_solutions
Out[]: ImageSet(Lambda(c1, pi*c1/b), Integers)*Imageset(Lambda(c1, pi*c2))

In[]: soln.domain
Out[]: (-oo, oo) x (-oo, oo)

In[]: soln.ind_vars
Out[]: {x, y}

In[]: soln.parameters
Out[]: {a, b}
```



#### Set Infrastructure

Building the basic set infrastructure include
- Facilitating basic Set operations
   - Complement and Set Difference
   - Intersections
   - Union

- Other Set Properties
   - Cardinality
   - Equality of Sets

- Usability options
   - Conversion to Relational
   - Conversion to Dict
   - Extraction of Parameters and substituting it with some particular value
   - Conversion to lists

**Complement and Set Difference**
```
In[]: s1 = Interval(0, 2)

In[]: s1.complement()
Out[]: (-∞, 0) ∪ (2, ∞)

In[]: s2 = s1.complement(S.Complex)
Out[]: ℂ - (0, 2)

In[]: 1 in s2
Out[]: False

In[]: I in s2
Out[]: True
```


**Intersection**
```
In[]: s1 = imageset(n, 2*n, S.Integers)

In[]: s2 = imageset(m, 2*m + 1, S.Intergers)

In[]: Intersection(s1, s2)
Out[]: ∅

In[]: solve(sin(x), x).intersection(Interval(0, 4))
Out[]: {0, π}

In[]: s = imageset(n, n*pi, S.Intergers)*imageset(m, m*pi, S.Integers)

In[]: s.intersect(Interval(0, 4))
TypeError: Cannot intersect Sets of different dimensionality

In[]: s.intersect(Interval(0, 4)*Interval(0, 4))
Out[]: {(0, 0), (0, π), (π, 0), (π, π)}
```


**Union**
```
In[]: s1 = imageset(n, 2*n, S.Integers)

In[]: s2 = imageset(m, 2*m + 1, S.Intergers)

In[]: Union(s1, s2)
Out[]: ℤ
```


**Cardinality**
```
In[]: S.Natural.cardinality
Out[]: Aleph(0)

In[]: S.Reals.cardinality
Out[]: Aleph(1)

In[]: FiniteSet(1, pi, E).cardinality
Out[]: 3
```


**Equality of Sets**
```
In[]: s1 = imageset((x, y), (cos(x), sin(y)), S.Reals*S.Reals)

In[]: s2 = imageset((x, y), (sin(x), cos(y)), S.Reals*S.Reals)

In[]: Eq(s1, s2)
Out[]: True

In[]: s3 = imageset(n, n**2, S.Integers)

In[]: s4 = imageset(m, m**2 - 2*m + 1, S.Intergers)

In[]: Eq(s3, s4)
Out[]: True

```


**Conversion to dictionaries**
```
In[]: soln = solve(sin(x)*sin(y), (x, y), input_set = Interval(0, 4)*Interval(0, 4))

In[]: soln
Out[]: FiniteSet((0, 0), (0, π), (π, 0), (π, π))

In[]: sol_dict = soln.as_dict(x, y)

In[]: sol_dict
Out[]: [{x: 0, y:0}, {x: 0, y:π}, {x:π, y:0}, {x:π, y:π}]

In[]: (x + y).subs(sol_dict[0])
Out[]: 0
```

**Boolean to set and set to Boolean conversions**


TODO: write examples for all the feature the set infrastructure will have.

### 2. Rewriting the current solvers to return set and splitting of various solvers

This is the most import portion of project.
After we have build the basic set infrastructure, we will be ready to improve the
current solvers. The first task in this sub task will be identifying different
solvers and sperating them. The task of identifying different solvers is
partially completed in the audit I did on solvers. The new solvers will have
a unified public interface as `solve(<equation>, <variables>, input_set = <domain>)`
The input set defines the domain of variables we using. Because getting all
solutions might not be possible in general we can restric our domain to answer
the question "Have we found all soltions?". If the answer to this question is
negative we will return an unevaluated solution object and we will return
set as a solution if and only if have found all the solutions in the give
domain.

The solve will be modularised broadly into various solvers across domains, that is
Integers, Reals and complexes.

**TODO**: write some examples

### 3. Implementing new algorithms and further improving the solvers and benchmarking

#### Singularities
In some areas it is important we know what are the critical points of
a functions. For example while evaluating imageset for a internal, the
algorithm is correct only if the given function is continuous in the given
Interval. Finding singularities is also important in plotting as by that we will
be able to cut the graph it reaches very large values. For example
plotting `1/x` renders to this pretty useless plot.

![Plot 1/x](https://github.com/hargup/sympy/wiki/sing.png)

If we can identify `0` as the point where `1/x` takes infinitely large value we
can avoid plotting till *infinity*.

The current function `sympy.calculus.singularities` is written by me, but it
works only for rational functions. I plan to extend this functionality to more
general functions.

```
In[]: singularities(1/x, x)
Out[]: {0}

In[]: singularities(tan(x), x)
Out[]: ImageSet(Lambda(C1, C1*pi), Integers())

In[]: singularities(exp(1/x), x)
Out[]: {0}
```

#### Radical Denesting

Using the polynomial formulas for higher degree polynomials returns deeply
nested radicals, which are seldom usable. It is necessary that we simplify them
and reduce the depth of nesting.

Our current work is an implementation of these papers
[http://www.almaden.ibm.com/cs/people/fagin/symb85.pdf](http://www.almaden.ibm.com/cs/people/fagin/symb85.pdf) *excluding the last two sections
[Simplifying Square Roots of Square Roots by Denesting](http://www.cybertester.com/data/denest.pdf)

I propose to implement the remaining sections of the **This** paper and then
I plan to implement denesting of Ramanujan's Nested Radicals. And if time
permits I'll try to implement root denesting algorithm from the work of R. Zippel
and S. Landau

```
In[]: rootdenest(sqrt(1 + sqrt(3)) + sqrt(3 + 3*sqrt(3)) - sqrt(10 + 6*sqrt(3))
Out[]: 0

In[]: rootdenest((2**(S.One/3) - 1)**(S.One/3))
Out[]:
  3 ___   3 ___    2/3 3 ___
  ╲╱ 6    ╲╱ 3    2   ⋅╲╱ 3
- ───── + ───── + ──────────
    3       3         3

In[]: rootdenest((7*(20)**(S.One/3) - 19)**(S.One/6))
Out[]:
  3 ___  2/3    2/3 3 ___
  ╲╱ 2 ⋅3      3   ⋅╲╱ 5
- ────────── + ──────────
      3            3
```

**Notes**

I have no major plans for summer and I will contribute full time for 40 - 50
hours a week. My college restart in mid July but I will still be able to
contribute full time since there will no exams or tests.

# Timeline (tentative)

#### Community Bonding period (21st April - 19th May) and Week 1 and 2 and 3

My summer vacation will start from 25th of April and I can start coding right
away. As I mentioned in the Execution part I have divided the project into
three parts and after completion of each part we have code that can be merged
and used right away.

* Create an unevaluated solve class
* Create basic set infrastructure

* Week 4, 5, 6 and 7


Rewriting and refactoring the current solvers code into various smaller modules
and then making it return a set.


#### Week 8

Fix Errors from deprecation. A lot of modules depends on solve and changing the
behaviour of it can break them. It is important that I fix them before my code
can be merged. Here a list of test failures if solve raises
a `NotImplementedError` for every call https://gist.github.com/hargup/9468786.

#### Week 9, 10 and 11

* Implement general singularity finder
* Implement radical denesting
* Write the test cases from "Review of Symbolic Solvers"

#### Week 12 and 13

* Final brush up. And buffer period.


<!---
How do I fit in?
-----------------

I have been working on sympy from quite some time. We had a lot of discussion
on improving the solvers and other issue here ... . I have read the code of the
current solvers and I'm aware of the most of the working of current solvers and
I have documented them here. Though I've read the code for solving Multivariate
equations I'm not confident I understand them properly.

Main points from the discussion on the github-PR
-------------------------------------------------

- Hints system not necessarily needed.
- API to map multivariate sets back to the variables.
- Setting up domain
-->


How do I fit in?
-----------------

I have been working with sympy from quite some time. I'm familiar with
a significant section of the solvers code and I'm aware of the challenges
of this project. Some of my contributions to sympy are directly relevant to the
completion of this project. For example I'm the author of the
`sympy.solvers.solve_univarite_inequality` and `as_set` method for booleans.
As I mentioned in the singularities sections the current implementation is
authored by me. Also I have contributed the code for imageset evaluation
for intervals.
I am confident that I have the skills and the experience to succesfully
complete the project.

Though there are some loose ends like I don't have a very clear idea of how
multivariate solvers work and I don't claim to have read all the papers
I mentioned in the citation but I can fill these gaps in the pre gsoc period,
and some other details can be worked out during the coding period.


Relevant Issues/ Discussions and References
---------------------------------------------

[Action Plan for improving solvers. #2948](https://github.com/sympy/sympy/pull/2948) This contains a lot of discussion on solvers and
various other aspects of computer algebra systems. Especially the comments by
Professor Richard Fateman are worth reading.

[syntax for results of solve() and dsolve()](https://groups.google.com/forum/#!topic/sympy/QMr7dds8tSI), it is a very old thread (May 2009) and it
mainly compares the output of solve() of Maple and Mathematica.
<!---
Issue of solve() is recurrent and old and hence it is important.
-->

[Add cardinality to sets #2995](https://github.com/sympy/sympy/issues/2995)

[Review of Symbolic Solvers](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.44.9444&rep=rep1&type=pdf)

[Simplification of Nested Radicals](http://www.computer.org/csdl/proceedings/focs/1989/1982/00/063496.pdf) by Susan Landau

[How to tangle with Nested Radicals](http://link.springer.com/article/10.1007%2FBF03024284) by Susan Landau

[How to denest Ramanujan's Nested Radicals](http://pdf.aminer.org/001/059/825/simplification_of_nested_radicals.pdf)  by Johannes Blomer

[note on “Zippel Denesting” ](http://www.sciencedirect.com/science/article/pii/074771719290004N) by Susan Landau

[Simplification of expressions involving radicals ](http://www.sciencedirect.com/science/article/pii/S0747717185800146) by Richard Zippel

[Square root denesting #3192](https://github.com/sympy/sympy/issues/3192)

[Denesting by Bounded Degree Radicals](http://books.google.com.np/books?id=MUgsCkndkdsC) Page 53

[Decreasing the Nesting Depth of Expressions Involving Square Root](http://researcher.watson.ibm.com/researcher/files/us-fagin/symb85.pdf)

[Simplifying Square Roots of Square Roots by Denesting](http://www.cybertester.com/data/denest.pdf)

[find singularities for any expression #2925](https://github.com/sympy/sympy/pull/2925)

[ Comments on Sets in Computer Algebra Systems, especially including Infnite Indexed Sets](http://www.cs.berkeley.edu/~fateman/papers/sets.pdf)


[#6659](https://github.com/sympy/sympy/issues/6659)  solve is a giant mess

[#6766](https://github.com/sympy/sympy/issues/6766)  getting consistent output from solve until a Solution class is available

[#4333](https://github.com/sympy/sympy/issues/4333)  solve should give all solutions

[#6798](https://github.com/sympy/sympy/issues/6798) solve() should be able to tell you when it knows it's found all the solutions

[#4678](https://github.com/sympy/sympy/issues/4678)  Have solve return RootOf when it can't solve equations

[#7074](https://github.com/sympy/sympy/issues/7074)  solve(floor (x)-5,x) should not raise NotImplementedError

[#5464](https://github.com/sympy/sympy/issues/5464) solve(inequality) should have an option to return a set of intervals

https://groups.google.com/forum/#!topic/sympy/OW1ezjt_E5c
