#  About me
Hi, I am a second year undergradute student at Bits-Pilani, India pursuing dual degree in B.E(Hons) Electronics and Instrumentation and M.Sc (Hons) Economics.
## Contact Information
  
**Name**           : Akshay

**Email**          : akshaynukala95@gmail.com

**Github**         : akshayah3

### Programming Background and Environment
I have been using Python for a year now and I can say that I am quite comfortable working with it.Apart from that I have a decent knowledge of Java and C++.I use Ubuntu 13.10 as my work machine and have been using git for 3 months now ,so I would say that I have grasped it's basics.Sublime Text 2 is my primary choice for editors.

##Contributions to Sympy(From earliest to latest)
Most of my work has been on the Geometry module, so I can say that I know the codebase pretty well.
###Merged:
* Normal Lines to Ellipse [#2811](https://github.com/sympy/sympy/pull/2811) merged in [#2828](https://github.com/sympy/sympy/pull/2828)

* Intersection method of an Ellipse [#2857](https://github.com/sympy/sympy/pull/2857)

* Reflect method extended for all lines [#2896](https://github.com/sympy/sympy/pull/2896)

* Blocking Imaginary Points [#2912](https://github.com/sympy/sympy/pull/2912)

* Intersection method of a Line [#2930](https://github.com/sympy/sympy/pull/2930)

* Distance method of the Ray returns wrong results [#2950](https://github.com/sympy/sympy/pull/2950)

###Issues reported:
* Ray intersection problem [#2941](https://github.com/sympy/sympy/issues/2941)

##Why this project
Extending the Geometry module to 3-dimensions would be a great addition to sympy as most of the geometric computations require entities to be present in a 3-d space.And note that currently there are no computational libraries in PYTHON which support 3-d objects.And the classes like GeometryResult would increase the flexibility of the geometry module as a computational geometry module. 

# Project Idea
##Abstract
###3-Dimensional Geometry
The current geometry module restricts the functionality of it's entities to a 2-dimensional space.I sould like to extend the 3-dimensional functionality to some of the currently supported entities like Point, Line, Segment, Ray and implement a separate class for Planes as they are an important part of 3-d. As the algorithms used for 2-d cannot be extended to include the 3-d functionality so all the algorithms should be implemented from scratch.

###Conics
Currently the geometry module only supports 2 conics i.e Ellipse and Circle.So I would like to extend this to include Parabola and Hyperbola(including Rectangular Hyperbola) classes.

###GeometryResult
Many a times in Geometry when one is dealing with symbolic entities,assertions cannot be
guaranteed and for these cases presently Sympy simply returns False.Instead of this it would be better to return an expression which might help the user in further calculations.This class would contain the following methods, to name a few:
* is_similar
* is_parallel
* is_concyclic
* is_perpendicular
* encloses_point
* is_tangent
* is_convex
* contains
* collinear
* are_coplanar

##Classes
These are the classes I am planning on implementing
*  Point (Implementing from scratch)
*  Line (Implementing from scratch)
*  Plane
*  Parabola
*  Hyperbola
*  GeometryResult

Existing classes which have to be changed
* Polygon
* GeometricEntity
* Utils
* Curve

##Implementation

Point is the fundamental entity on which the entire geometry module rests on.So implementing the point class first is necessary,.Line and plane classes will be built with this point class.As all these classes are being implemented from scratch we should ensure that the changes in these classes will not break the functionality of other classes(Polygon, Curve, geometric entity).Hence these classes should be changed accordingly to support the new Point and Line class.
.
#Prototype
###Point
    >>>a = Point(1,2,3)
    >>>b = Point(2,3,4)
    >>>a.distance(b)
    Output: sqrt(3)
    >>>c = Point(2,3)  #Whenever only 2 co-ordinates are specified the z co-ordinate is taken as zero by default
    >>>a.distance(c)
    Output: sqrt(11)
###Line
    >>>a = Line(Point(1,2,3), Point(2,3,4))
    >>>a.equation()
    Output: x - 1/1 = y-2/1 = z-3/1 = t #Note that the default parameter is t
    >>>a.arbitrary_point('k')
    Output: Point(k + 1, k+2, k+3)
    >>>a.direction_ratios()
    Output: [1,1,1]
    >>>b = Line(Point(1,2,3),Point(1,2)) #Z co-ordinate of the second point is 0
    >>>b.equation()
    Output: x-1/0 = y-2/0 = z-3/-3 = t
    >>>b.direction_ratios()
    Output: [0,0,-3]
    >>>a = Line(Point(1,2,3),Point(2,3,4))
    >>>b = Line(Point(5,5,5),Point(-8,-6,-3))
    >>>a.intersection(b)
    Output: Point(-1.5, -0.5, 0.5)
###Plane
    >>>a = Plane(Point(1,-2,0),Point(3,1,4),Point(0,-1,2))
    >>>a.equation()
    Output: 2x-8y+5z = 18 
    >>>a.normal_vectors()
    Output: [2,8,5]
    >>>b = Line(Point(5,5,5),Point(6,6,6))
    >>>a.intersection(b)
    Output:Point(-18,-18,-18)
    >>>a.is_parallel(b)
    Output:False
    >>>a.is_perpendicular(b)
    Output:False
    >>>a = Plane(Point(2,-1,0),normal_vectors=[1,1,0])
    >>>a.equation()
    Output: x+y-1= 0
    >>>a.angle_between(Line(Point(1,-1),direction_ratios=[2,1,2])
    Output: pi/4 
###Geometry Result
    >>>x,y,z = map(Symbol,'xyz')
    >>>p1,p2,p3 = Point(x,y),Point(y,z),Point(2*x*y,y)
    >>>Point.is_collinear(p1,p2,p3)# As the points are symbolic the is_collinear method of the point will call the is_collinear method of the GeometryResult class
    Output:Points will be collinear if z - y - 2*y*z + 2*y**2 == 0
    >>>a,b,c,d = map(Symbol,'abcd')
    >>>l = Line(Point(a,b),Point(c,d))
    >>>e = Circle(Point(0,0),1).is_tangent(l)
    Output:The line is tangent if [{a == c} and [{b == d}]] # Instead of False 
###Hyperbola
    >>>a = Hyperbola(Point(0,0),2,3)
    >>>a.equation()
    Output:x**2/4 - y**/9 = 1
    >>>a.eccentricity()
    Output: sqrt(13)/2
    >>>a.asymptotes()
    Output: [Line(Point(0,0),Point(1,1.5)),Line(Point(0,0),Point(-1,1.5))]
###Parabola 
    >>>a = Parabola(Point(0,0),a).equation()
    Output: y**2 = 4*a*x # The default parabola is symmetric/parallel to the y axis.
    >>>a = Parabola(Point(2,3),2,x).equation() #The argument x makes the parabola parallel to the x-axis
    Output: (x-2)**2 = 8(y-3)
    >>>a = Parabola(Point(0,0),0.5).tangent_lines(-1,2)
    Output: Line(Point(0,-2),Point(-0.5,0)

###Note
This is just a prototype which includes two or three methods of any given class. 

#Timeline
This timeline has been made keeping in mind the 40 hour requirement.I am not planning on taking any vacations during summer.

###Community Bonding period
Objectives-
* Note the methods to be implemented in each class.
* Decide the structure of all the classes.

###Week 1 
Objectives-
* Implement the Point class(Includes the functionality for 2-D and 3-D Points)
*Write unit tests.

###Week 2-4
Objectives-
* Line class(Includes the functionality for all lines, segments, rays in 2-D and 3-D with a common Linear entity class)
* Write unit tests

###Week 5
Objectives-
* Make sure that the code for the classes like Polygon , Curve, Geometric entities doesn't break because of the implementation of the above classes.
* Adding tests
* Submit my first PR
 
###Week 6-7 
Objectives-
* Implementation of the Plane class.
* Make sure that it integrates properly with the existing Geometry module.
* Write unit tests. 

###Week 8-9
 Hyperbola and Rectangular Hyperbola Class
Objectives-
* Implementing the Hyperbola class
* Implementing the Rectangular Hyperbola class
* Write unit tests

###Week 10
Objectives-
* Implementing the Parabola class
* Write unit tests
   
### Week 11
Objectives-
* Implementing the GeometryResult class and integrating it with the code.
* Adding tests

###Week 12 
Objectives-
* Make sure that the module works well as a whole 
* Make sure that the code is extensively tested
* Make sure that the code is properly documented 
   
###Week 13
* Buffer period.
* Removing bugs.
