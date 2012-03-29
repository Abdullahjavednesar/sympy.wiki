Personal Details
---------------- 
**Name** : Bharath M R

**Email**: catchmrbharath@gmail.com

**IRC**: catchmrbharath on freenode

**Github Username**: catchmrbharath

Background and Skills
-----------------------
I am a fourth year Electrical Engineering student at IIT Madras, India. 
I have a decent knowledge of programming. I started out with C++, which I mainly use to compete in algorithm contests. I started using python(scipy and numpy) as an replacement for scilab to most of my assignments in Electrical Engineering. I have mainly used python for filter design, numerical linear algebra, and minimization problems in Electrical Engineering. I also have a decent knowledge of the Django framework and was one of the developers of www.shaatra.org/2011/main/home.

I work on a Linux Mint Debian Edition machine and I am a ardent user of Vim. I started using git seriously in the last 3-4 months and I am still discovering the tool. 

Project
-------
A plotting module is an essential part of any CAS language. It helps to visualize functions and understand the intricacies which might not be possible with analytic results. Sympy already has an plotting module for plotting explicit functions. I would like to implement the plotting module for implicit funtions. The project will aim at implementing an extension to the existing plotting module which will be able to graph implicit functions and region plots.
The implementation of the plotting module will be based on the publication [1]. 

Implementing a backend for SVGFig will also be a part of my project. This will allow SymPy to plot functions on live.sympy.org. 

Schedule
==========
Community Bonding Period
------------------------
1) Explore the current source code and make a major contribution.
2) I would also try to fix the problems in Krastanov's pull request().
3) Read through Jeff Tupper's MSc thesis which deals with Interval Arithmetic in detail.

### Week 1
Implement the basic plotting as mentioned in Procedure 1 in [1] with mpmath interval arithmetic. 
###Week 2
Extend the mpmath library to implement functions which are not implemented in the main mpmath library. Try to get it merged into mpmath.
Add functionality for domain tracking. Test the plotting module with the changes.
###Week 3 - 4
Implement sub -pixel computation as mentioned in Algorithm 2[1]. Also add continuity tracking to interval arithmetic for the functions that SymPy will support.
###Week 5
Add branch cut tracking and improve the plotting module as given in [1].
###Week 5
Support exponential plotting.
###Week 6 
Write tests and documentation for the plotting module. Clean up the module based on the review. I should have a working plotting module based on mpmath interval arithmetic by the end of this week. This will allow us to plot almost any 2-D function in symPy. 
###Week 7-8
Write an interval arithmetic module similar to the mpmath module. Extend the plotting module to use Numpy for evaluating functions. The plotting module swill be supporting both Numpy and mpmath, the default being Numpy.
###Week 9 
Write a tutorial on how to use the implicit plotting module. This will be similar to Scipy Cookbooks. Add docstrings to Sphinx documentation. 
###Week 10 -11
Work on the backend for SVGFig. Integrate it with live.sympy.org.
###Week 12 - 13
Implement a basic adaptive sampling algorithm based on [2] for explicit plotting. This will allow us to speed up the plotting. 


