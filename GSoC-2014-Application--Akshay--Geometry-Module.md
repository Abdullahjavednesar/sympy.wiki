#  Basic information about me
###Name : Akshay
###Email : akshaynukala95@gmail.com
###Github : akshayah3

##Contributions to Sympy(From earliest to latest)
Most of my work has been on the Geometry module, so I can say that I know the code well in and out.
###Merged:
* Normal Lines to Ellipse [#2811](https://github.com/sympy/sympy/pull/2811) merged in [#2828](https://github.com/sympy/sympy/pull/2828)
* Intersection method of an Ellipse [#2857](https://github.com/sympy/sympy/pull/2857)
* Reflect method extended for all lines [#2896](https://github.com/sympy/sympy/pull/2896)
* Blocking Imaginary Points [#2912](https://github.com/sympy/sympy/pull/2912)
* Intersection method of a Line [#2930](https://github.com/sympy/sympy/pull/2930)
* Distance method of the Ray returns wrong results [#2950](https://github.com/sympy/sympy/pull/2950)

###Issues reported:
* Ray intersection problem [#2941](https://github.com/sympy/sympy/issues/2941)

# Project Idea
##Abstract
###3-Dimensional Geometry
The current geometry module restricts the functionality of it's entities to a 2-dimensional space.My proposal would be to extend the 3-dimensional functionality to some of the currently supported entities like Point, Line, Segment, Ray and implement a separate class for Planes as they are an important part of 3-d.I think this would be a good addition to sympy as there are currently no computational algebraic geometry module which includes 3-d in Python. As the algorithms used for 2-d cannot be extended to include the 3-d functionality so all the algorithms should be implemented from scratch.
###Conics
Currently the geometry module only supports 2 conics i.e Ellipse and Circle.So I would like to extend this to include Parabola and Hyperbola(including Rectangular Hyperbola) classes.
###Geometry Result
Many a times in Geometry when one is dealing with symbolic entities assertions cannot be
guaranteed.Currently for the mentioned scenario Sympy returns False.Instead of this it would be better to return an expression which might help the user in further calculations.This class should contain the following methods:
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
*  Point
*  Line
*  Plane
*  Parabola
*  Hyperbola
*  Geometry Result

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
    Output:The line is tangent if [{a: c}, [{b: d}]] # Instead of False 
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

* Week 1 Point class(Includes the functionality for 2-d and 3-d Points)
* Week 2-4 Line class(Includes the functionality for all lines, segments and rays.This will be a little long because this will require a lot of algorithms.)
* Week 5 Adding tests (These classes require extensive testing.)  
* Week 6-7 Plane class
* Week 8-9 Hyperbola and Rectangular Hyperbola Class
* Week 10 Parabola Class   
* Week 11 Geometry Result class
* Week 12 Documentation and Testing    
* Week 13 Buffer period.Make sure that these additions don't break the existing classes and removing bugs.

This is a prototype of the proposal meant for getting suggestions from the community.