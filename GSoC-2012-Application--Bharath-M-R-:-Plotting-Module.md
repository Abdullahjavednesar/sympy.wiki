Personal Details 
----------------
**Name** : Bharath M R

**Email**: catchmrbharath@gmail.com

**IRC**: catchmrbharath on freenode

**Github**: catchmrbharath

Background and Skills
--------------------
I am a fourth year Electrical Engineering student at IIT Madras, India. 
I have a decent knowledge of programming. I started out with C++, which I mainly use to compete in algorithm contests. I started using python(scipy and numpy) as an replacement for scilab to most of my assignments in Electrical Engineering. I have mainly used python for filter design, numerical linear algebra, and minimization problems in Electrical Engineering. I also have a decent knowledge of the Django framework and was one of the developers of www.shaatra.org/2011/main/home.

I work on a Linux Mint Debian Edition machine and I am a ardent user of Vim. I started using git seriously in the last 3-4 months and I am still discovering the tool. 

Project Synopsis.
----------------
A plotting module is an essential part of any CAS. It helps to visualize functions and understand the intricacies which might not be possible with analytic results. SymPy already has an plotting module for plotting explicit functions. I would like to implement the plotting module for implicit funtions. The project will aim at implementing an extension to the existing plotting module which will be able to graph implicit functions and region plots.An interval arithmetic library for Numpy will also be implemented. 

The implementation of the plotting module will be largely based on the publication [1]. 

I will also implement a plotting backend for [svgfig](http://code.google.com/p/svgfig/) and integrate it with [SymPy Live](live.sympy.org). This will allow us to plot functions on [SymPy Live](live.sympy.org). I will also be implementing a basic implementation of adaptive sampling based on [2].

Schedule
---------
My semester exams end on May 4th. I plan to work according to this schedule though there might be some uncertainties.

**Community Bonding Period**

* Explore the current code base for plotting. 
* Try to fix the problems in Stefan Krastanov's pull request [3].
* Read through Jeff Tupper's MSc thesis which deals with Interval Arithmetic in detail.

**Week 1 -2** 

Implement the basic plotting as mentioned in Procedure 1 in [1] with mpmath interval arithmetic. Modify experimental_lambdify to parse implicit functions.
#####Functionality:
```python
>>> plot_implicit([-1,1],[-3,3],'y < x + 1/3')
>>> plot_implicit([-1,1],[0,20],'y > x**2 - 1')
```
**Week 3**

Extend the mpmath library to implement functions which are not implemented in the main mpmath library line abs, Floor, acos etc. Try to get it merged into mpmath.
Add functionality for domain tracking. Integrate it to the plotting module.
#####Functionality provided
```python
>>> plot_implicit([-1,1],[[-5,5],'y < sqrt(x)')
>>> plot_implicit([-2,2],[-2,2],'abs(x) + abs(y) < 1')
```
**Week 4 - 5**

Implement sub -pixel computation as mentioned in Algorithm 2 [1]. Also add continuity tracking and Interval Sets to interval arithmetic for the functions that SymPy will support. Add support for binary operators like min, max.
#####Functionality
```python
>>> plot_implicit([-3.14,3.14],[-3.14,3.14],'Min(Cos(x) + sin(y, sin x + cos y) > Max()')
>>> plot_implicit([-1,1],[-5,5],'y > 1/x')
```
**Week 6**

Add branch cut tracking and improve the plotting module as given in Algorithm 3.2 [1].
```python
>>> plot_implicit([-1,8],[-2,7],'Floor(x) < Floor(y)')
```

**Week 7**

Support exponential plotting.
```python
>>> plot_implicit([-1,1],[-2,2],'x**(1/4)')
>>> plot_implicit([-1,1],[-2,2],'x**(2/5)')
```

**Week 8**

Write tests and documentation for the plotting module. Clean up the module based on the review. I should have a working plotting module based on mpmath interval arithmetic by the end of this week. This will allow us to plot almost any 2-D function in symPy.
 
**Week 9-10**

Write an interval arithmetic module similar to the mpmath module. Extend the plotting module to use Numpy for evaluating functions. The plotting module swill be supporting both Numpy and mpmath.

**Week 11** 

Write a tutorial on how to use the implicit plotting module. This will be similar to Scipy cookbooks. Add docstrings to Sphinx documentation. Get the code reviewed.

**Week 12 -13**

Work on the backend for svgfig. Integrate it with live.sympy.org. Add an adaptive sampling method for Krastanov's plotting module based on [2].

Implementation details.
-----------------------
I will be extending the BaseSeries class of [3] and writing a separate plot function for implicit functions. I will be using/modifying experimental_lambdify of [3] for parsing my expressions and evaluating the expressions. 

####Interval Arithmetic
 I will be extending the mpi class of mpmath for implementing domain and continuity tracking. Each function operating on the interval should update these boolean values.

#####Domain Tracking
We will have two boolean values `<c,d>` for each interval which determines whether interval is completely defined.

* `<c,d> = <T,T>` if the evaluation is well defined throughout the interval.
* `<c,d> = <F,F>` if the evaluation is not defined anywhere inside the interval.
* `<c,d> = <T,F>` if the evaluation may or may not be defined in the interval.

#####Continuity Tracking
We will have two boolean values `<e,f>` for each interval .
* `<e,f> = <T,T>` if the evaluation is continuous throughout the interval.
* `<c,d> = <F,F>` if the evaluation is not continuous anywhere inside the interval.
* `<c,d> = <T,F>` if the evaluation may or may not be continuous in the interval.

The interval Arithmetic module similar to the mpmath module will be implemented for Numpy evaluation.

####svgfig Backend
The svgfig backend will be similar to [3] backend for Matplotlib. The backend will follow the same class structure. As Google App Engine supports Numpy, I will use numpy for evaluations while using it as the plotting backend for live.sympy.org. The plot will be saved as a static file and rendered in an div element.

####Adaptive Sampling. 
Adaptive Sampling will be based on the implementation given in [2]. This would involve calculating the angle between three points, and depending upon a threshold for the angle, decide whether the curve has to be sampled between those points. This will involve modifying the plot function of [3] to integrate the changes.

Logistics / Disclaimers
------------------------
I have no plans for summer and hence I can dedicate 40 hours a week till July 31st. My next semester starts on August 1st. I have only 2 courses in the next semester and hence I think I will be still able to work 40 hrs a week. 

I am mostly a self taught coder. Though I use python regularly, my code is not always pythonic. Through this project, I would like to improve my knowledge of coding styles and practices. This will also be first big project in python, and I would be requiring some help in structuring my code. I think I will have a lot to learn from code reviews. 

References
-----------
[1] Reliable Two-Dimensional Graphing Methods for Mathematical Formulae with Two Free Variables, Jeff Tupper, SIGGRAPH 2001

[2] Adaptive polygonal approximation of parametric curves, Luiz Henrique de Figueiredo.

[3] https://github.com/sympy/sympy/pull/673





