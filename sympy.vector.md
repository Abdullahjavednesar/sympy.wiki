## Goals for Week 5

1. Write unit tests for CoordSysRect
2. Start implementing CoordSysRect

## **Overall high-level goals for the project**

1) Implementation of a basic Vector framework 

2) Implementation of the Del operator

3) Conversion to and from coordinate systems other than Cartesian

4) Having an API for doing vector math in different coordinate systems.

5) Computation of vector integrals over lines/surfaces/volumes.

6) Implementation of Coordinate System class, along with a Point class

7) Implementation of time-dependent functionality - time symbol, ReferenceFrames, moving Point

8) Implementation of LaTeX functionality


## **Rough timeline of implementation of the high-level goals**

_Week 3 - Week 4_

1. Design overall class/function structure, with unit tests for the core framework
2. Complete goals 1 and 2 (send a PR)

_Week 5 - Week 6_

1. Implement 6 - stationary CoordSysRect and Point classes. Should support initialization of new systems by origin translation as well as re-orientation.
2. Test the above framework

_(Mid-Term Evaluation)_

_Week 7_

1. Complete objective 3, write documentation

_Week 8-10_

1. Implement goal 7.

_Week 11-13_

1. Implement vector integrals.

## **Basic Class Structure (User-visible properties and methods)(WIP)**

### Vector(Expr)

**Attributes**

_1) components_

- Maps each BaseVector to relevant measure number, in the vector's expression

**Methods**

_1) dot_

_2) cross_

_3) normalize_

_4) magnitude_

_5) express(CoordSysRect system, variable=False)_

- If variables is true, any coordinate variables in the vector's expression are also re-expressed in 'system'.

### BaseVector(Vector, Dummy)

instances of type R.i. The 'components' property would just

**Attributes**

_1) system_

### CoordSysRect

**Attributes**

_1, 2 and 3) BaseVectors's i, j, k_

_4, 5 and 6) BaseScalar's x, y, z_

_7) Point origin_

- Every CoordSysRect will be assigned a Point instance to act as its origin. This prevents the CoordSysRect from having to have translational properties, but at the same time provides an API for the notion of an 'origin'.

**Methods**

_1) base\_scalars()_

_2) base\_vectors()_

_3) variable\_map(CoordSysRect other)_

- Returns a dict. Expresses coordinate variables of this frame in terms of those of 'other'.

- This method will be used in the re-expression of scalar functions in different systems	

_4) orient\_new_

- Same as physics.vector.ReferenceFrame.orientnew

_5) locate\_new(newname, position, variable_names=None, vector_names=None)_

- The new frame will not be re-oriented, its origin will just have the user-defined position wrt this CoordSysRect's origin's position.

_6) orient\_and\_locate\_new()_

_7) dcm(CoordSysRect other)_


### Point

Denotes a stationary point in 3D space. Will be extended later by MovingPoint.

**Methods**

_1) position\_wrt(CoordSysRect/Point other)_

_2) locate\_new(self, name, position)_

_3) express\_coordinates(CoordSysRect R)_

Would return the coordinates of this Point as a tuple, wrt coordinate system R

## Mock SymPy sessions using the new vector module

1) **_OABC is any quadrilateral in 3D space. P is the midpoint of OA, Q is the midpoint of AB, R is the midpoint of BC and S is the midpoint of OC. Prove that PQ is parallel to SR_**

    #Define a coordinate system
    >>> Sys = CoordSysRect('Sys')
    #Point O of the quadrilateral can be defined as the origin of Sys, without loss of generality
    >>> O = Sys.origin
    #Now define point A wrt O
    >>> a1, a2, a3 = symbols('a1 a2 a3')
    >>> A = O.locatenew('A', locate_type='vect', locate_amount=[a1*Sys.x + a2*Sys.y + a3*Sys.z])
    #Similarly define points B and C
    #P is the midpoint of OA
    #You could define it wrt O
    >>> P = O.locatenew('P', locate_type='vect', locate_amount=[A.pos_from(O) + (B.pos_from(A) / 2)])
    #Or wrt A
    >>> P = A.locatenew('P', locate_type='vect', locate_amount=[B.pos_from(A) / 2])
    #Another form of API I plan to support
    >>> P = A.locatenew('P', locate_type='coord', locate_amount=[(b1-a1)/2, (b2-a2)/2, (b3-a3)/2])
    #Similarly define points Q, R and S
    >>> PQ = Q.pos_from(P)
    >>> PQ.__class___
    <class 'sympy.vector.vector.VectorAdd'>
    >>> SR = R.pos_from(S)
    >>> cross(PQ, SR)
    0
    >>> PQ.cross(SR) == Vector.Zero
    True

Jason: This (`A = O.locatenew('A', locate_type='vect', locate_amount=[a1*Sys.x + a2*Sys.y + a3*Sys.z]`) is a really heavy api. What is the locate_type kwarg for? It'd be nice if this was more like the current api and simpler.

2) **_Using the module without a CoordSysRect class_**

(Not sure of how to name them, but in this demo, (x, y, z) are the coordinate variables and (i, j, k) are the basis vectors)

    >>> from sympy import *
    >>> from sympy.vector import *
    >>> v = 5*i + x*j + 3*z**2*k
    >>> v
    x*j + 3*z**2*k + 5*i
    >>> delop
    Del(R)
    >>> delop^v
    k
    >>> v ^ i
    (-x)*k + 3*z**2*j

Jason: I'm not a big fan of overloading the bitwise or (^) python symbol for these operations. The current vectors do it and the algebraic geometry module uses it for wedge I think (but that's the same mathematical notation). Also, do you think it is a good idea to "reserve" i,j,k for unit vectors?

3) **_Vector simplification_**

    >>> from sympy import *
    >>> from sympy.vector import *
    >>> R = CoordSysRect('R')
    >>> q = Symbol('q')
    >>> vect = (sin(q) + cos(q))**2 * R.i + (1 - 2*cos(q)**2) * R.j - 5 * R.k
    >>> simplify(vect)
    (2*sin(q + pi/4)**2)*R.i + (-cos(2*q))*R.j + (-5)*R.k
    >>> trigsimp(vect) == simplify(vect)
    True

4) **_Do the following vectors form a basis for R^3: {(2,-3,1), (4,1,1), (0,-7,1)}?_**

To check if the vectors can form a basis, we check if the 3 conventional basis vectors can be expressed in terms of the
given vectors.
First, define b1, b2 and b3 as the vectors in question

    >>> b1 = 2*R.i - 3*R.j + R.k
    >>> b2 = 4*R.i + R.j + R.k
    >>> b3 = - 7*R.j + R.k

Define three Symbols as the coefficients of the linear multiples

    >>> x, y, z = symbols('x y z')

Now check if R.i = x*b1 + y*b2 + z*b3n returns a valid solution. If yes, do the same for R.j and R.z. If all three have some solution (not necessarily same), the vectors do form a basis.

    >>> solve(R.i = x*b1 + y*b2 + z*b3, x, y, z)
    >>>

solve returned None. Hence, solution does not exist.
Therefore, the given vectors cannot define a basis for R^3.

5) **_The Del operator_**

Define two vector fields randomly

    >>> u = R.x**2 * R.i + 4 * R.j - R.y**2*R.z * R.k
    >>> v = 4 * R.i + R.x*R.y*R.z * R.k

Confirm the last product holds

    >>> lhs = delop ^ (u ^ v)
    >> rhs = u * (delop & v) - v * (delop & u) + (v & delop) * u - (u & delop) * v
    >>> simplify(lhs) == simplify(rhs)
    True 