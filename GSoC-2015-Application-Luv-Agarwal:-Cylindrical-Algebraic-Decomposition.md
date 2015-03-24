# About Me

## Personal Background

Hello, I am Luv Agarwal a sophomore at IIIT - Hyderabad, India pursuing a degree in B-Tech in Computer Science with MS by research in Computational and Natural Sciences. I work on ubuntu 14.04 and use vim and sublime interchangeably as my text editor. I have done coding in a low level language ARM and various high level languages (C, C++, PHP, Python, javascript). I have been using git (with bitbucket) for around 1.5 years, github and mercurial for around a year and quite familiar with their workflow.

## Username and Contact Information

**Name**            :   Luv Agarwal

**University**      :   [International institute of Information Technology - Hyderabad](http://iiit.ac.in)

**Email**           :   agarwal.iiit@gmail.com

**Github Username** :   [luviiit](https://github.com/luviiit)

**Time Zone**       :   IST (UTC+05:30)

**Blog**            :   http://luvagarwal.blogspot.in/

## Contributions to SymPy

**merged** https://github.com/sympy/sympy/pull/8931<br/>
**unmerged** https://github.com/sympy/sympy/pull/8858

# The Project

## Motivations and Overview

Some terms and variables used later:

- CAD - Cylindrical Algebraic Decomposition
- Projection | Projection operator - A component of CAD algorithm.
- CAD tree - the tree data-structure used by CAD algorithm
- cell - a node of CAD tree
- level of a cell- height of a cell in CAD tree
- F - input formula. For ex. `ForAll((x), And(x**2 - y > 0, x*y < 1))` 
- F\_qf - quantfier free standard formula of F. For above example its value is `And(x**2 - y > 0, x*y - 1 < 0)`
- A - list of polynomials occuring in F. For above example its value is `[x**2 - y, x*y - 1]`
- B - coarsest square free basis of A
- k - level
- truth value of a cell - truth value of F\_qf on this cell
- candidate cell - cell whose truth value is not determined

Solving real multivariable polynomial systems is a crucial feature for a Computer Algebra System in a long term. Currently, we don't have support for handling such systems.

There are several algorithms that are used to deal with such systems.

CAD algorithm is the best algorithm known till date to deal with real polynomial systems in general. In time, there are different modifications done in CAD in order to improve it's performance to solve different problems or workout some special cases. Some of these enhancements are as follows:

* Hong's improved Projection operator (This operator is complete and is used in place of the original projection operator introduced by Collin)
* George E. Collins and Hoon Hong's Partial Cylindrical Algebraic Decomposition for Quantifier Elimination.
* Adam W. Strzebonski Cylindrical Algebraic Decomposition using validated numerics - used to reduce the algebraic number computations

## How others tackle?

As Wolfram states
"As The primary method used by the Wolfram Language for solving real polynomial systems and real quantifier elimination is the CAD algorithm. There are, however, simpler methods applicable in special cases."

In Wolfram language CAD implementation uses the Collins-Hong algorithm (Partial CAD as mentioned above) with <i>Brown-McCallum projection operator</i> for a special condition - `if set of input polynomials is a well-oriented set` and <i>Hong projection operator in general</i>. While contruncting CAD, we need to deal with plenty of algebraic number computations (computationally intensive) which can sometimes be omitted by using Strzebonski's genealogy-based  method using validated numerics backed up by exact algebraic number. 

## PROJECT PLAN

The project comprise of implementation of following things:

1. Cylindrical Algebraic Decomposition with Hong's improved projection operator. (reference[1] and [3])
2. Hong's partial CAD derived from complete CAD^ to perform quantifier elimination. (reference [2])
3. A platform to solve real polynomial inequalities using CAD.

### ALGORITHMS

Given n polynomials in r variables, the objective of CAD algorithm is to divide complete r dimensional space in <b>cells</b> such that each of the n polynomials is <b>invariant</b> on each cell. In other words each input polynomial has the same sign over complete cell and therefore each cell can be denoted by a sample point (and a definition) which can be used to calculate the sign of each polynomial over every point in that cell.

Now I will explain the algorithms in some more detail in following way:

**1**. CAD in two parts:

    1.1 a general CAD algorithm assuming all algebraic numbers are rational numbers so that I can represent all the numbers exactly in numerical form and don't have to deal with algebraic number manipulations which will help focus more on understanding the principles of the algorithm.

    1.2 workout for removing the assumption in 1.1

**2**. partial CAD using complete CAD^ to perform quantifier elimination.

**3**. Inequalities solving

### 1.1 General CAD algorithm with assumption

Input: a set of polynomials in r variables.<br/>
Output: r-dimensional <i>cells</i> each represented by a <i>sample point</i> and a <i>definition</i><br/>

```
1. compute the coarsest squarefree basis of input polynomials using basis

2. Apply projection operator iteratively r-1 times so that we end up with projection polynomials (proj(A), proj^2(A), ... proj^(r-1)(A)) where proj^(k+1)(A) = proj(proj^k(A)).

3. Start from proj^(r-1)(A).
    Let the roots of these polynomials be a[1], a[2], ..., a[n]
    
    Set cells = [(b[1], ), (a[1], ), (b[2], ), (a[2], ), ..., (a[n], ), (b[n+1], )]
    where b[i] is any rational number between a[i-1] and a[i] for i in {2..n}
    b[1] is any rational number less than a[1]
    b[n+1] is any rational number greater than a[n]
    Now each cell is a one-dimensional point.

4. Now define each cell using define_base.

5. Extension phase:

    level = 1
    for p in reverse(projection_polynomials):
        level += 1
        A = p
        cells_new = []

        # cells = [(b[1][1], .., b[1][level]), (b[2][1], .., b[2][level]), ..., (b[m][1], .., b[m][level])]
        for cell in cells:
            A = A(cell) # substitute the cell into A
                        # Now A is polynomial in variable x[level]
            A = basis(A)
            r = isolate_roots(A)
            cells_new.extend([cell.append(root) for root in r])
        cells = cells_new
        now define all these new cells using define
    
    Now we have the cells and their definitions.
```


### 1.2 workout for removing assumption: (lines having leading '+' are added in above algorithm)

```
1. compute the coarsest squarefree basis of input polynomials using basis

2. Apply projection operator iteratively r-1 times so that we end up with projection polynomials (proj(A), proj^2(A), ... proj^(r-1)(A)) where proj^(k+1)(A) = proj(proj^k(A)).

3. Start from proj^(r-1)(A).
    Let the roots of these polynomials be a[1], a[2], ..., a[n]

+   if not root.is_rational: represent it with polynomial over `Q` and isolating interval.
    Set cells = [(b[1], ), (a[1], ), (b[2], ), (a[2], ), ..., (a[n], ), (b[n+1], )]
    where b[i] is any rational number between a[i-1] and a[i] for i in {2..n}
    b[1] is any rational number less than a[1]
    b[n+1] is any rational number greater than a[n]
    Now each cell is a one-dimensional point.

4. Now define each cell using define_base.

5. Extension phase:

    level = 1
    for p in reverse(projection_polynomials):
        level += 1
        A = p
        cells_new = []

        # cells = [(b[1][1], .., b[1][level]), (b[2][1], .., b[2][level]), ..., (b[m][1], .., b[m][level])]
        for cell in cells:
+           # cell = (b<sub>i,1</sub>, .., b<sub>i,level</sub>)
+           α, B[1], B[2], ..., B[level] = simple(cell)
+           # B's are the polynomials over Q
+           # α is an algebraic number represented by an polynomial over Q and an isolating interval such that B[j](α) = b[i][j]
            A = A(cell) # substitute the cell into A
                        # Now A is polynomial in variable x[level]
+           # Now A is a polynomial over Q(α)
            A = basis(A)
            r = isolate_roots(A, extension=α)
            cells_new.extend([cell.append(root) for root in r])
        cells = cells_new
        now define all these new cells using define
    
    Now we have the cells and their definitions.
```

ii) Partial CAD to perform quantifier elimination:

    a) After the construction of children of the cell try to determine the truth value of F\_qf on as many children as possible
    Function: `evaltv`
    
    b) Try to determine the truth value of cell if a) is successful. If it is determined then try to determine the truth value of as many ancestors as possible dropping the subtree of the cell whose truth value is determined.
    Function: `prptv`

    b) Intead of simply running `bfs` over the CAD tree (as we did in extension phase of above algorithm) we will choose cells such that it will result in `dropping of more subtrees`. For example we can choose cells based on their level, type of cell (sector or section), et al.
    Function: `choose`

### FUNCTIONS:

##### 1. proj

![p1](https://cloud.githubusercontent.com/assets/7158765/6762510/912044d6-cf87-11e4-9b70-ba09a0bc4a87.png)

![p2](https://cloud.githubusercontent.com/assets/7158765/6762509/911f6746-cf87-11e4-909d-fab3098bb736.png)

![proj2_new](https://cloud.githubusercontent.com/assets/7158765/6762508/911638c4-cf87-11e4-8a49-df862908ee59.png)


1. Collin's original projection operator is the union of PROJ1 and PROJ2
    
2. Hong's improved projection operator is the union of PROJ1 and PROJ2*

As both Collin's and Hong's projection operators are complete but the Hong's operator is more efficient so I will implement Hong's operator.

##### 2. simple

Input: α and β both represented in form of a polynomial and an isolating interval<br/>
Output: γ, fnew, gnew where γ represented in form of polynomial and an isolating interval; fnew and gnew are polynomials over `Q` such that fnew(γ) = α and gnew(γ) = β.<br/>

```
>>> simple(f, g, f_interval, g_interval)
>>> (h, h_interval, fnew, gnew)
```

Algorithm: (from reference [4])

```
1. r = resultant(f.subs({x: x-t*y}), g.subs({x: y}), y)
2. calculate least t (say t1) such that gcd(r, r.diff(x)) is of degree = 0.
   Set h = r(x, t1)
3. by repeated bisection of f_interval and g_interval construct h_interval such that
h_interval = f_interval + t1*g_interval and h_interval is an isolating interval for h representing γ.
4. b = gcd(f(γ - t1*x), g(x), extension=γ) # γ is the root represented by h and h_interval
5. gnew = -(trailing coefficient of b)
   fnew = x - t1*gnew
```


##### 3. normal

Input: a polynomial over Q(α) and an isolating interval representing a root β<br/>
Output: a polynomial over Q and an isolating interval representing β<br/>

```
>>> normalize_roots(f, f_interval)
(fnew, fnew_interval)
```

Algorithm:
TODO


##### 4. isolate_roots

Input: list of squarefree polynomials over Q(α)<br/>
Output: list of Interval's containing the roots and a mapping which maps these intervals to the corresponding polynomials<br/>


```
>>> isolate_roots([x-sqrt(2), x+1], extension=sqrt(2))
[((-3/2, -1/2), (1, 3/2)), (1, 0)]
>>> # _[1] is the mapping of _[0] in the input polynomials
```

Algorithm:
```
using `dup_isolate_real_roots_sqf` (currently raises DomainError for AlgebraicField) isolate the roots of the given squarefree polynomials to the accuracy that no interval overlaps.
```
For making `dup_isolate_real_roots_sqf` work for algebraic field following features (and possibly others) need to be added in AlgebraicField:

1. inequalities: current status is as follows:
```
>>> a.convert(sqrt(2)) > 1
UnificationFailed: can't unify ANP([1, 0], [1, 0, -2], QQ) with 1
```
To workout this error we can either change the number on rhs to `a.convert(1)` or change accordingly in `__lt__` of `ANP`. Which one is better?


2. `a.log`: not implemented
```
>>> a  = AlgebraicField(QQ, sqrt(2))
>>> a.log(2, 2)
NotImplementedError:
```

##### 5. count_roots

Input: a polynomial over Q(α) and an interval<br/>
Output: number of roots of the polynomial in the given interval<br/>

Already implemented as `count_roots`

todo: make `count_roots` work for polynomials over algebraic numbers.

Current status:
```
>>> a = Poly(x**2-sqrt(2), extension=sqrt(2))
>>> a.count_roots(0, 10)
0
```

##### 6. define_base
TODO

##### 7. define
TODO

##### 8. choose

Input: D (CAD tree)<br/>
Output: return a cell c<br/>

Algorithm: TODO


##### 9. signg
Input: square free polynomials and cells with isolating intervals in increasing order.<br/>
Output: a 2-d array of of size <b>no of cells</b> by <b>input polynomials</b> in which index <b>i</b> by <b>j</b> gives the sign of jth polynomial over ith cell <br/>

Algorithm: TODO

##### 10. signj
Input: projection polynomials of kth level and cells at that level<br/>
Output: sign of each projection polynomial over each cell represented in a form of a 2-d array<br/>

Algorithm: TODO


##### 11. evaltv

Input: A , F\_qf, r, k, Proj<sup>r - k</sup>(A), cell at level k-1<br/>
Output: This algorithm tries to computes the truth value of F\_qf over each cell (children).<br/>

This algorithm uses the following result (from Theorem 2.7 in reference [2]) to determine the truth value of F\_qf:<br/>
A<sup>(k)</sup> ⊆ Proj<sup>r - k</sup>(A) where `k` is the level of children cells, A<sup>(k)</sup> is the set of polynomials from A which are build only from variables in {r<sub>1</sub>, r<sub>2</sub>, ..., r<sub>k</sub>}<br/>
So what it does is it computes the sign of Proj<sup>r - k</sup>(A) using `signj` and then using the above result tries to calculate the truth value of F\_qf.<br/>

**To make it more clear I will take an arbitrary example and simultaneously explain the algorithm as follows:**

Let `F_qf` be `Or(And(x*y + y > 0, x**2 - 3*x + 2 > 0), x + y**3 < 0, y + y**2*z < 0) and`
variable order as [x, y, z] then<br/>
A = [x\*y + y, x\*\*2 - 3\*x + 2, x + y\*\*3, y + y\*\*2\*z]<br/>
r = 3<br/>

Now as per the definition of A<sup>(k)</sup>:<br/>
A<sup>(1)</sup> = [x\*\*2 - 3\*x + 2]<br/>
A<sup>(2)</sup> = [x\*y + y, x\*\*2 - 3\*x + 2, x + y\*\*3]<br/>
A<sup>(3)</sup> = [x\*y + y, x\*\*2 - 3\*x + 2, x + y\*\*3, y + y\*\*2\*z]<br/>

Let input `k = 2`<br/>

From the above result we know that A<sup>(2)</sup> ⊆ Proj<sup>r - k</sup>(A).<br/>

Now we determine the sign of each polynomial in Proj<sup>r - k</sup>(A) over all children using `signj`.
So by above result we have sign of each polynomial in A<sup>(2)</sup> i.e. [x\*y + y, x\*\*2 - 3\*x + 2, x + y\*\*3] over each children<br/>

Finally:
```
for cell in children:<br/>
    # try to determine the truth value of F\_qf by substituting the sign of known Polynomials<br/>
    F_qf -> Or(And(known, known), known, Gt(x\*y + y\*\*2\*z, 0))<br/>
```

##### 12. prptv

Input: D (partial CAD tree), a cell c of level k, k, f (number of free variables), quantifier (if any) on variable x<sub>k+1</sub> <br/>
Output: determine the truth value of cell c and as many ancestors as possible and drop the subtree of the cell whose truth value has been determined.<br/>

Algorithm:
```
1. c' = c; k = level of c
2. if k < 0:
       return
3. if k >= f:
       if quantifier == Exists and at least a single child of c' has truth value == True:
           c'.truthvalue = True
       elif quantifier == ForAll and at least a single child  of c' has truth value == False:
           c'.truthvalue = False
       else:
           return
   else: # below free variable space
       if truth value of every child of c' is True:
           c'.truthvalue = True
       elif truth value of every child of c' is False:
           c'.truthvalue = False
       else:
           return
   # drop the subtree of c'
   c'.children = None
   k -= 1
   c' = c'.parent
   # recursively call the same function
   prptv(D, c', k, f, ...)
```

## API

Cylindrical Algebraic Decomposition: cylindrically_decompose
```
>>> cylindrically_decompose(x**2 + y**2 < 1, [x, y])
And(-1 < x, x < 1, -sqrt(-x**2 + 1) < y, y < sqrt(x**2 - 1))

>>> cylindrically_decompose(x**2 + y**2 > 1, [x, y])
Or(And(Or(y < -sqrt(-x**2 + 1), y > sqrt(-x**2 + 1)), x <= 1, x >= -1), x < -1, x > 1)
```

Quantifier Elimination: `resolve`
TODO

Inequalies solving: `solve`
TODO


## Timeline

**community bonding period and week 1**
* implement `proj`, `isolate_roots`, `basis`, `count_roots`. Submit a PR.

**week 2**
* implement `simple`, `normal`

**week 3**
* implement a `cell` class, add test cases for above functions
* design and implement `choose` with an efficient structure for arrangement of the cells so that it will be able to return the best possible cell without comparing all cells everytime it is called.

**week 4 - week 5**
* implement `define_base`, `define`

**week 6 - week 7**
* use above implementations in function: `cylindrically_decompose`, add test cases, bug fixes. Submit a PR with working `cylindrically_decompose`.

**week 8 - week 9**
* implement `signg`, `signj`, `evaltv`, `prptv` and few other small functions

**week 10 - week 11**
* use these above implemeted functions to implement
   - `resolve`
   - `solve`
Submit a PR.
   
**week 12 - week 13**
* add complete tests, bug fixes, complete documentation with working of the algorithm

If I am able to complete the work before time (which I guess) then I will start work on using validated numerics to avoid some algebraic number computations (reference [5]).

## References
[1]: Quantifier Elimination for Real Closed Fields by Cylindrical Algebraic Decomposition by George E. collins<br/>
[2]: Partial Cylindrical Algebraic Decomposition by George E. Collins and Hoon Hong<br/>
[3]: An Improvement of the Projection Operator in Cylindrical Algebraic Decomposition by Hoon Hong<br/>
[4]: Loos, R. G. K., and Collins G. E. Resultant Algorithms for Exact Arithmetic on Algebraic Numbers<br/>
[5]: Cylindrical Algebraic Decomposition using validated numerics by Adam W. Strzebonski<br/>

