Personal Details 
----------------
**Name** : Manoj Babu K

**Email**: manoj.babu2378@gmail.com

**IRC**: Manoj on freenode

**Github**: manoj2378

About Me
--------------------
        
     I am a 3rd year Undergraduate student pursuing my Btech in Mining Engineering at IIT Kharagpur, India.During my 
second year i have done many web related projects in php and django.In my third year 1st semister i have developed a nude
 image detector using the A14 algorithm in MATLAB.This semister i have developed a GUI for reading and writing GIS 
shapefiles in python using shapefile.py(GSoc 2011 project) and wxpython.I am comfortable with Git and subversions too.Recently 3 of my patches got merged into sympy.I am a Windows user but comfortable with linux also.

My Contribution to Sympy
--------------------------
        
          I have written numerical evaluation of weierstrass elliptic,zeta,sigma funcitons,neville theta, inverse jacobian functions.Can we put them in mpmath ??
        After going through the sympy code base i have improved the gamma function so if gamma(improper fraction) is called a*gamma(properfraction) be returned. A sort of simplification. https://github.com/sympy/sympy/pull/1132
        Improved rewriting function for sin cos tan etc. https://github.com/sympy/sympy/pull/1152
        Added some identities in trigsimp() . https://github.com/sympy/sympy/pull/1202

Project Idea
--------------------
        
       I would like to work on improving the simplification ,term rewriting algorithms and pattern matching skills as  
listed in GSoc ideas page.

Tentative Schedule
--------------------
Till March 21st I will go through the Code base.

* Week 1- Week 2:
     Improving the Wild and match functions such that they match is meaningful..
     like if suppose user needs to match 2*cos(2*x) the match(a*cos(2*b)) function retruns b = x/2 which user does not need.
     Infact it checks b.is_Symbol() and if its true returns the value else no match is found.May be a new function is req-
     uired to implement this.This is required for my further work.
* Week 3 :
     Implementation of Trigonometric Simplification ref: paper by fu.
     As i have already done some groundwork on this it would be easy to complete this in a week .By that time match function
     i have improved may come handy.I am presently stuck with implementing Rulelist2.
* Week 4 -5 :
     Formatting the rewrite function such that e.rewrite(func, arg) makes a little more meaning or a multiple or power of the
     function i.e if user wants the expr rewritten as sin(x)**2 or e**2*x.If there is a double arg func of which user needs
     only terms involving one arg should be rewritten?
     Will also use an external Prolog database so that anytime developers can dump the expression and rewrite() can easily 
     grab the right ones and return. 
     Add verbatim and semi-verbatim modes to rewrite()
* Week 6 :
    Implementing similarity measure between expression trees.
* Week 7 -8:
    Expression complexity measures using Kolmogorov Expression Complexity.
* Week 9 -10:
     Implementing expressions signatures and heuristic equivalence testing.
* Week 11 -12: 
     Implenting Semantic Macthing.


