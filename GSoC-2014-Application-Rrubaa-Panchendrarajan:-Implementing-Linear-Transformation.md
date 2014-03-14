## AIM
Implement all the functions related to linear transformation.

## Personal Information
Name: 		Rrubaa Panchendrarajan

University: 	Universiy of Moratuwa

Email: 		ruba.11@cse.mrt.ac.lk

		pruba16@gmail.com

GitHub username: RubaP


## Biography
I am a Computer Science and Engineering undergraduate from University of Moratuwa. Now I am in the end of my 2nd year.

## Implementation

**Defining a transformation**
Linear transformation is a function that maps a vector space V into vector space W.
>>V=VectorSpace(x,y)

>>W=VectorSpace(x-y,x+2y)

>>T=Transformation(V,W)

>>v=Vector(-1,2)

(-1,2)	
>>w=T.transform(v)

(-3,3)

**Domain and codomain of T**
V is called the domain of T and W is called the codomain of V.

>>T.domain()
V
>>T.codomain()
W

**Image and preimage**
w is called the image of  v under the transformation T. The set of all images of vectors in V is called the range of  T and the set of all v in  V such that T(v)=w is called the preimage of w.

>>T.image(v)
(-1,2)
>>T.preimage(w)
(-3,3)
Supporting the property
The function is called a linear transformation of V into W if the following two properties are true for all v and u in V and for any scalar c.
	T(u+v)=T(u)+T(v)
	T(cu)=cT(u)

>>V.isTransform(W)
true
>>V=VectorSpace(x)
>>W=VectorSpcae(x**2)
>>V.istransform(W)
False

**Linear Transformation defined by a matrix**
Let A be a mxn matrix. The function T is defined by T(V)=AV is a linear transformation from Rn  into Rm.

>>V=VectorSpace(x,y)
>>A=Matrix([[3,0],[2,1],[-1,-2]])
>>T=Transformation(V,A)
>>v=Vector(2,-1)
(2,-1)
>> w=T.transform(v)
(6,3,0)


**Transformation from matrix to matrix**
>>A=Matrix()
>>T=Transformation(A,A.Transpose)
>>a=Matrix([[1,2],[2,3]])
>>T.transform(a)
Matrix([
        [1,2],
        [2,3]])

**Differential operator as linear transformation**
E.g.	T: f --> f’ +2f
T(x**2+5x) = 2x**2+12x+5

**Integration as linear transformation**
E.g.	T(p)= ∫p(x).dx from -1 to 1
T(x**2)=2/3

**Kernel of linear transformation**
Let  T: V --> W be a linear transformation. Then the set of all vectors v in V that satisfy T(v)=0 is called the kernel of  and is denoted by ker(T)
>>V=VectorSpace(x,y)
>>W=VectorSpace(x-2y,0,-x)
>>T=Transformation(V,W)
>>T.ker()
={0}

**Range of linear transformation**
Range of T: V --> W is the set of all vectors w in W that are images of vectors in V. That is 
range (T)={T(v) : v is in V}

**Finding the basis for kernel, range**

**Finding the dimension**
nullity(T) : dimension of kernel of T
rank(T) : dimension of range of T
dimension of the domain : rank + nullity

>>V=VectorSpace(x,y,z)
>>A= Matrix([[1,0,-2],[0,1,1],[0,0,0]])
>>T=Transformation(V,AV)
>>T.rank()
2
>>T.nullity()
1

**Finding the standard matrix for a linear Transformation**
>>V=VectorSpace(x,y,z)
>>W=VectorSpace(x-2y,2x+y)
>>T=Transformation(V,W)
>>T.transformMatrix()
Matrix([
[1,-2,0],
[2,1,0]
])

**Composition of linear transformation**
The composition of T, of T1 : Rn  Rm with T2 : Rm  Rk is defined by,
T(v) = T2(T1(v))

>>V=VectorSpace(x,y)
>>W=VectorSpace(x-y,x+y)
>>Y=VectorSpace(x/2,y/2)
>>T1=Transformation(V,W)
>>T2=Tranformation(V,Y)
>>T=T1.composite(T2)

>>v=(5,3)
>>T.transform(v)
(1,4)

**Standard matrix for composition**
Standard matrix for composition will be the multiplication of standard matrix of each

>>V=VectorSpace(x,y,z)
>>W=VectorSpace(2x+y,0,x+z)
>>Y=VectorSpace(x-y,,z,y)
>>T1=Transformation(V,W)
>>T2=Tranformation(V,Y)
>>T=T1.composite(T2)

>>A1=T1.transformMatrix()
Matrix([
[2,1,0],
[0,0,0],
[1,0,1]
])
>> A2=T2.transformMatrix()
Matrix([
[1,-1,0],
[0,0,1],
[0,1,0]
])
>>A=T.transformMatrix()
Matrix([
[2,-2,1],
[0,0,0],
[1,0,0]
])
>>A1*A2
Matrix([
[2,-2,1],
[0,0,0],
[1,0,0]
])

**Inverse of a linear transformation**
If the standard matrix A of a linear transformation T has inverse then T is also invertible

>>V=VectorSpace(x,y,z)
>>W=VectorSpace(2x+3y+z,3x+3y+z,2x+4y+z)
>>Y=Transformation(V,W)
>>Y.isinvertible()
True
>>A=Y.transformMatrix()
Matrix([
[2,3,1],
[3,3,1],
[2,4,1]
])
>>A**(-1)
Matrix([
[-1,1,0],
[-1,0,1],
[6,-2,-3]
])
>>Y1=Y.inverse()
>>Y1.transformMatrix()
Matrix([
[-1,1,0],
[-1,0,1],
[6,-2,-3]
])

**Finding matrix relative to nonstandard basis**
Defining a nonstandard basis for a vector space and Finding the transformation matrix.

>>B=Basis((1,2),(-1,1)))
>>B1= Basis((1,0),(0,1)))
>>V=VectorSpace(x,y,B)
>>W=VectorSpace(x+y,2x-y,B1)
>>T=Transformation(V,W)
>>T.tranformMatrix()
Matrix([
[3,0],
[0,-3]
])

**Transition Matrix**
Matrix for a linear transformation T: V  V depends on the basis of V. The matrix for T relative to a basis B is different from the matrix for T relative to another basis B’.
Transition matrix from B to B’: P
Transition matrix from B’ to B: P**-1

>>B=Basis((-3,2),(4,-2))
>>B1=Basis((-1,2),(2,-2))
>>P=B.transitionMatrix(B1)
Matrix([
[3,-2],
[2,-1]
])
>>P1=B1.transitionMatrix(B)
Matrix([
[-1,2],
[-2,3]
])

**Similar matrix**
For square matrices A and A’ of order n, A’ is said to be similar to A if there exists an invertible matrix P such that A’ = P**-1AP

>>A=Matrix([[2,-2],[-1,3]])
>>A1=Matrix([[3,-2],[-1,2]])
>>A.similar(A1)
Matrix([
[1,1],
[0,1]
])

## Reference
Elementary linear Algebra 6th Edition by Ron Larson
Chapter 6: Linear Transformations