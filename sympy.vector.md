## **Concrete, immediate goals for immediate week**

Week 3-

1. Write up mock SymPy sessions/code snippets for different specific use cases of the vector module.
2. Draw the complete UML diagram for over-all design of the vector module.
3. Push a PR with unit tests for basic functionality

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

_8) express\_coordinates(Point p)_

### Point

Denotes a stationary point in 3D space. Will be extended later by MovingPoint.

**Methods**

_1) position\_wrt(CoordSysRect/Point other)_

_2) locate\_new(self, name, position)_
