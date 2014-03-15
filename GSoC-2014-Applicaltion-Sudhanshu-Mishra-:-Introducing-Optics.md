```This proposal is still in progress```

## About me
###Basic Information
**Name** Sudhanshu Mishra<br/>
**Email** mrsud94@gmail.com<br/>
**IRC** debugger22<br/>
**GitHub** debugger22<br/>
**Blog** http://lifelesscode.blogspot.com<br/>

###Background Work and Programming Skills
I am a second year undergraduate student of Information Systems at BITS Pilani, India.
I like Physics and I've been using Python for almost two years.
Following are some of the open source projects that I created using Python:
* [BinPy](https://github.com/BinPy/BinPy) For electronics computation and simulation. It is a library to provide a base to develop circuit based applications and educational software on top of it. BinPy is a clear representation of fundamentals. Everything has been written from scratch such as gates, logical operations, etc. This package does not depend on any external library other than pure Python.
We want to extend the hardware programming concepts to Python.
* [Jarvis](https://github.com/IEEE-BITSG/Jarvis) A small attempt to clone Jarvis like system using Google's STT and TTS.
* [Sentiment Analyzer](https://github.com/debugger22/sentiment-analyzer) A sentiment analyzer especially for tweets.

A few of my other projects can be seen at https://github.com/debugger22. I use xubuntu, Sublime text for development. I've been using Git for a long time and have mastered the basics.
## Contributions to sympy
* [Removed useless argument, added tests for wigner.racah(), Fixed error for half integers](https://github.com/sympy/sympy/pull/2992) which fixed [Issue 2767](https://github.com/sympy/sympy/issues/2767)

## The Idea
### Abstract
After considering the traditional areas of application; celestial mechanics, relativity and quantum mechanics, we can extend our examination to other areas of physics which would appear, from the literature, to be using computer algebra efficiently: fluid mechanics, plasma physics, optics, perturbation technology, continuum mechanics, numerical analysis for physics, mechanics, non-linear evolution equations, theoretical chemistry and other applications.

My proposal intends to add to solve problems related to optics in SymPy.

We already have tools and library of Vectors and Three Dimensional Coordinate Geometry, but here we have something crucial and constructive to be introduced to SymPy. It is optics. There's a lot to explore in it.

This new addition will enable the users to solve Optics related problems very easily, rather than penning down the long and untidy formulas for solving equations after equations. It's about give the data and take away the result. Don't care about the arduous mid-way, dealing with non-linear equations under the baffling sign convention. Why should we care for this? We want the result.

Introducing optics using SymPy will reduce a lot of effort in teaching, learning and the practical applications of the same. My project will cover majorly following branches of optics:

* General Optics
* Wave Optics
* Major results used in optics

###Inspiration
My project proposal idea is inspired from my affection towards physics. Using the power of SymPy's mathematics it would be very easy to implement the results in optics. This idea is inspired by a book **Waves and Optics Simulations** by __[Consortium For Upper-Level Physics Software](http://physics.gmu.edu/~cups/wo.html)__.

This is the discussion in the mailing list, that led to finalizing my GSoC project idea:
* https://groups.google.com/forum/#!topic/sympy/brvlmJtmUgM

###Theory
####General Optics
######Concepts of light rays, reflection, refraction, optical path, Fermat's principle and dispersion.
To derive one of the most fundamental principles in geometrical optics, it is appropriate to define a quantity called the optical path. The path ```d``` of a light ray in any medium is given by the product _velocity_ times _time_ i.e ```d=vt```.

Results involving refraction using Prism(including thin prism), Lens Formula, Lens Makers' Formula will also be covered in this part. We can not go much into geometrical optics as it would require graphical representations of the diagram. Only generalized results would be implemented.

It is common in Physics to describe fields in terms of variational principles. Perhaps the oldest variational principle in physics is Fermat's principle governing geometrical optics. It reduces to Snell's law of refraction for a special case. Refraction matrix, translation matrix, paraxial approximation and the cardinal points can be implemented using this.

The time ```T``` a point of the electromagnetic wave needs to cover a path between the points ```A``` and ```B``` is given by:<br/>
![Fermat's Principle](http://debugger22.github.io/images/sympy/fermatsprinciple.png)<br/>
```c``` is the speed of light in vacuum, ```ds``` an infinitesimal displacement along the ray, ```v = ds/dt``` the speed of light in a medium and ```n = c/v``` the refractive index of that medium.

Later on, after adding wave optics, few results like Fresnel and Fraunhofer diffraction along with dispersion will be implemented.

######Small Aberrations
A quantity of considerable interest in classical optics is the _Strehl_ definition `S`, which is defined as the ratio of the light intensity at the maximum of the diffraction pattern to that of the same instrument without aberrations. i.e.

![Strehl Ratio](http://debugger22.github.io/images/sympy/strehl_ratio.png)<br/>
![Strehl Ratio Area](http://debugger22.github.io/images/sympy/strehl_ratio_area.png) is the area of the aperture.

####Wave Optics
Partial differential equations are central to our understanding of physics. By using SymPy's PDE solvers we can demonstrate the similarities and differences between the various equations of wave optics.

Following are some topics which can be covered under Wave Optics:

* Classical Wave Equation, SHM, Superposition
>abcd
* Fourier Analysis
* YDSE and Fresnel's Bi-Prism
* Maxwell's Equations
* Scattering

####Major results used in optics
######Fresnel's Integrals
Fresnel integrals, S(x) and C(x), are two transcendental functions that are used in optics, which are closely related to the error function (erf). They arise in the description of far field Fresnel diffraction phenomena, and are defined through the following integral representations:

![Fresnel's Integrals](https://upload.wikimedia.org/math/1/a/0/1a04b2260300d3784dcc9848aed9e9c1.png)<br/>
The simultaneous parametric plot of S(x) and C(x) is the Euler spiral (also known as the Cornu spiral or clothoid).

######Computations related to thin lenses
One of the most widely used thing in optics is computations related to thin lenses. This portion will contain all the results helpful in solving problems related to thin lenses.

######Cauchy's Equation
The first successful attempt to represent the curve of normal dispersion by an equation was made by Cauchy. His equation represents the curves in the visible region.

###Implementation
**Note:** Prototype examples have been provided wherever necessary. These examples are just the prototypes.

####General Optics
I'll start with vector representation of rays, planes. Using vectors I'll introduce specular reflection in which the direction of a reflected ray is determined by the vector of incidence and the surface normal vector.Given an incident direction ```di```  from the surface to the light source and the surface normal direction ```dn```,  the specularly reflected direction ```ds``` will be:

![Specular Reflection](https://upload.wikimedia.org/math/8/c/b/8cbd3bca3dbaba1d68a34d8368045b95.png)<br/>

```python
>>> from sympy.physics.optics import *
>>> from sympy import sqrt
>>> r1 = Ray(sqrt(3), sqrt(3), sqrt(3)) #A unit vector(Not necessarily) This Ray class will inherit Vector
>>> n = Vector(a, b, c)  #Normal vector to the plane
>>> p = Plane(x0,y0,z0, normal=n)  #Equation of plane
>>> r2 = p.incident(r1)  #r2 will be the reflected ray
```
Cartesian sign convention will be followed everywhere dealing with the rays.
######Fermat's Principle and Snell's Law
```python
>>> from sympy.physics.optics import *
>>> A = Point(a, b, c)
>>> B = Point(p, q, r)
>>> f = FermatsPrinciple(A=A,B=B,c=speed)  #his formula will be able to find any parameter when others are provided
>>> T = f.T  #Minimum time
>>> S = f.S  #Optical path
```
Similarly Snell's law will also take few parameters and compute others

######Lens Maker's Formula
```python
>>> from sympy.physics.optics import *
>>> mFormula = LensMakersFormula(n=a, n0=b, r1=c, r2=d)  #This formula will be able to find any parameter when others are provided
>>> P = mFormula.P  #Power of the lens
```
Similarly thin lens equation will also be implemented.


###Timeline
#####Community Bonding Period(April 21 - May 19)
**Goal** : Community bonding
* During this period I'll majorly focus on interacting with the contributors of ```sympy.physics.mechanics``` and ```sympy.physics.vector``` and ask guidance from my mentor which will make it easier for me to implement geometrical optics because it will be the most challenging part of my project.
* I might also start coding in this period.

#####Week1 - Week5(May 19 - June 24)
**Goal**: Implement Complete General Optics
* I'll start with simple things like light rays, fundamental principles of reflection and refraction, Fermat's principle and move to typical concepts such as Small Aberration.
* It will be a major portion of my project.

#####Week6 - Week7(June 25 - July 8)
**Goal**: Fix Bugs, Write Docs and tests, Send a PR

#####Midterm Evalution
* During this period I'll start writing code for waves.
* Fix bugs if any

#####Week8 - Week10(July 9 - July 31)
**Goal**: Write complete Wave Optics
* During this period I'll work on topics like Fourier Analysis, YDSE, Scattering, etc.

#####Week11(August 1 - August 8)
**Goal**: Write Major results used in optics
* During this period I'll write the functions discussed above in theory.

#####Week12(August 8 - August 19)
**Goal**: Fix Bugs, Write Docs and tests, Get the PR merged

###References
* W. Brouwer, _Matrix Methods in Optical Instrument Design_, Benjamin(1963)
* E. L. O'Neill, _Introduction to Statistical Optics_
* F. A. Jenkins, H. E. White, _Fundamentals of Optics_, McGRAW-HILL
* Max Born, Emil Wolf, _Principles of Optics_, Cambridge University Press
* https://en.wikipedia.org/wiki/Fermat%27s_principle
* https://en.wikipedia.org/wiki/Fresnel_integral
* [Uses Made of Computer Algebra in Physics](http://www.sciencedirect.com/science/article/pii/S0747717108800508)