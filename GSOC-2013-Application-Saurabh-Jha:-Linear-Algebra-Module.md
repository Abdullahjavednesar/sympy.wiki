This application is a work in progress. I am expecting it to get more sharpened as it approaches the deadline

# Personal Background
 Name : Saurabh Jha
 University / current enrollment: Guru Nanak Dev University, Regional Campus, Gurdaspur, Punjab, India/Third year computer science undergraduate student 
 Contact: 
   Email: saurabh.jhaa@gmail.com
   IRC: Saurabh
   github: SaurabhJha

# Programming Background
  I have one and a half year experience with python and for the past few months, I have started writing idiomatic python, though I won't claim I have absolutely mastered python language. I also have some amount of experience  writing C, Java and Scheme/Lisp
  I think python is a wonderful language because it facilitates in rapid development and the bugs are somewhat easier to fix in comparison to compiled languages like C and Java. I think what python lacks is low level control but since we are building a high level application, we don't need that much control over system resources. The speed of any computer algebra system comes from the algorithm it implements, not the language.
  The most advanced standard library I have used in python is a url fetching library urllib2 while working on a project of a web crawler.
  I am now fairly comfortable with git and github. I can now focus on actual work rather than the idiosyncrasies of the git. 

# Contributions to Sympy
  https://github.com/sympy/sympy/pull/1452(Merged)
  https://github.com/sympy/sympy/pull/2021(WIP)
 

# Project

Linear Algebra is an important part of a Computer Algebra System. Currently linear algebra is implemented in sympy in a way that has cause some duplication and incomplatibilites between polys module and matrix module like
https://code.google.com/p/sympy/issues/detail?id=1850
https://github.com/sympy/sympy/pull/1840

This proposal is based on discussions in irc with Aaron Meurer and reading of archives in mailing lists.

http://groups.google.com/group/sympy/browse_thread/thread/bda446046424ea4a/f0923435d11793b8?lnk=gst&q=Linear+Algebra+polys#

http://groups.google.com/group/sympy/browse_thread/thread/c62066049ac74716/c108d468055a2568?
lnk=gst&q=Linear+Algebra+polys#c108d468055a2568

http://groups.google.com/group/sympy/browse_thread/thread/74b9ba9f22e5259f/6bafee5d1a969879?lnk=gst&q=Linear+Algebra+polys#6bafee5d1a969879

http://groups.google.com/group/sympy/browse_thread/thread/64197e1a1257a31e/e86ccb457a7e6388?lnk=gst&q=Linear+Algebra+polys#e86ccb457a7e6388

We need a new architecture of matrix module because of these expected benefits
    *  More uniform representation
    *  More abstract linear algebra system
    *  Optimized algorithms for each of the ground types.
    *  Better interface and handling of sprase matrix and dense matrix.
    *  Speed
I am personally very much interested in this project because upon it's successful completion, I hope to apply in machine learning problems (contemporarily matlab and octave has been used)

My knowledge of linear algebra is mostly self taught, after a somewhat rigorous course in high school. I had no problems understanding approximately ninty percent of matrix module in sympy
     
What to do:
     Rewrite matrix module so that it has a layered architecture
     Rewrite matrix module to be more like polys
     	       

My proposal for Google Summer of Code is to rewrite linear algebra module to be more like the polys module, where matrices are more abstract they are now, that is, the manipulation of matrices are independent of the internals of the matrices as long as matrices on operations are themselves compatible with each other(like, in addition, number of rows and columns should be same and in multiplication, number of columns in first matrix should be equal to number of rows of second matrix). My objective is to implement the exact same domains or ground types as in polys module and have a layered architecture consisting of four layers.

# Technical Details

## First we need basic ground domains. These domains will be the same as ploys which are as follows
### Abstract Domains
  These are not to be instantiated. These will just contain common methods for use in Concrete Domain.
  Using the template
  * <ClassName>(<ParentClass>), we need these--
  * Domain(object)
  * Ring(Domain)
  * Field(Ring)
  * SimpleDomain(Domain), base class for simple domains
  * RealDomain(CharacteristicZero, SimpleDomain)
  * CompositeDomain(Domain), base class for composte domains	
### Concrete Domain
   These are meant to be instantiated and will be actually used in the matrix module. Using the template 
  * <ClassName>(<ParentClass>) 
  * FiniteFields(Field, SimpleDomain) 
  * Integering(Ring, CharacteristicZero, SimpleDomain)
  * PolynomialRing(Ring, CompositeDomain)
  * RationalField(Field, CharacteristicZero, SimpleDomain)
  * FractionField(Field, CompositeDomain)
  * AlgebricField(Field, CharacteristicZero, SimpleDomain) 
  * ExpressionDomain(Field, CharacteristicZero, SimpleDomain)
### Implementation Domain
    These are not meant to be instantiated. They provide interface of ground domains with python, gympy, sympy  and mpmath basic types.
  * <ClassName>(<ParentClass>)
  * PythonFiniteField(FiniteField, simpledomain)	       
  * PythonIntegerRing(IntegerRing)
  * GympyRationalField(RationaField)
  * mpmathRealDomain(RealDomain)

When the basic domains are placed, we can now have the architecture of matrix module. This is similar to polys module but there also some marked differences. 

## Architecture of Polys Module
The main benefits of layered architecture is to separate out the difficulties to individual levels. We should focus on speed in the bottom part of the module and usability in the upper part of the module. Also we will have an orthogonal organisation of code base because of this hierarchal organisation.
The architecture of the Matrix module is explained bottom up.

### Level 0
  The basic representation of matrices. The implementation will be the same as existing one, in terms of lists. I think lists, being a mutable data type will facilitate in operations on matrices that involving slicing, like upper triangle or getting a particular row or column.


### Level 1
  Contains the basic functions that are to be used by the above levels. This 
  * Basic arithmetic operations like addition, subtraction and multiplication of matrices. 
  * Matrix Operations like calculating determinant, upper triangle, lower triangle, reduced row echelon form, cofactors of elements, adjoint, diagonalized matrix, inverse of a matrix, extract trace and hessian
  * Algorithms for matrix decomposition
  * Methods for sparse and dense matrix.

### Level 2
  Using the functions of Level 1 construct object oriented structures based on properties of matrix(sparse vs dense). Only to be used internally inside sympy.

### Level 3
  Creating the user interface functionality of Module. Matrices should be objects in own right and should feel to users like variables. 
# Timeline:
### week[1]:: Implementing Basic Domain
### week[2]:: Implementing Field, Ring, Simple Domain, Composite Domain
### week[3]:: Implement FiniteFields, IntegerRing, PolynomialRing and Rational Field
### week[4]:: Implement FractionField, AlgebricField, ExpressionDomain 
### week[5]:: Implementing Implementation Domain


After implementation of the ground domains, I plan to implement the layered architecture of matrices

### week[6]:: Implementing Level 0, Implement the basic representation of matrices in terms of lists.
### week[7]:: Implementing basic arithmetic operations for matrices for sprase and dense matrix
### week[8]:: Implementing specific matrix functions 
### week[9]:: Implementing class for Dense Matrix and enclosing methods
### week[10]:: Implementing class for Sprase Matrix and enclosing methods
### week[11]:: Implementing user interface such that Matrices are themselves objects just like variables. The aim is to get Matrix module position where it can be used just like we manipulate and use matrix manually
### week[12]:: Writing Documentation, clear inconsistencies
 
 