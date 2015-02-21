#About me

##Contact Information

***Name*** : Shivam Vats  
***University*** : Indian Institute of Technology, Kharagpur  
***email-id*** : shivamvats.iitkgp@gmail.com  
***github username*** : shivamvats   

##Personal Information
My name is Shivam Vats, a second year undergraduate student at IIT Kharagpur, India. I am pursuing a degree in Mathematics and Computing. I use Ubuntu 14.04 LTS on my workstation and GVim (with some really cool extensions) as my primary text editor. I've been using Winpdb for debugging for some time now, and think it's really awesome. I've been coding in C and C++ for over 3 years and in Python for over a year and am proficient in all three of them now. 

I have had a fairly decent exposure to various topics in Maths, with courses taken including those in Linear Algebra, Computational Number Theory, Probability and Statistics, Discrete Mathematics, ODE and PDE besides familiarity with real and complex analysis and abstract algebra.


#The Project  
##Motivation
Currently CSympy lacks the ability to represent a series and compute the series expansion of a function. Series expansion and series manipulation is of fundamental importance in dealing with many mathematical operations like, integration, solving differential equations, function approximation, etc.

Though a closed form for any series is always helpful for manipulations, in many cases it is not possible. In such situations we usually do series manipulations with only a part of the series (say till powers of `n`). Thus, effectively we get polynomials to deal with. It is for this reason, that a decent polynomial arithmetic capability is a prerequisite for series expansion.  

##The Plan
Since having a polynomial module is so important, I plan to divide my project in two halves, the latter depending on the former:  
* Extend polynomial capabilities by porting Sympy's sparse polynomial implementation  
* Using sparse representation, implement Series class    

###Porting Sympy's sparse Polynomial