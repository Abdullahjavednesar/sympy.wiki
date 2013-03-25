# Basic information about me
**Name** : Manoj Kumar 

**Email** : manojkumarsivaraj334@gmail.com

**IRC** : ManojKumar

**Github** : Manoj-Kumar-S

**Blog** : [http://manojbits.wordpress.com/](http://manojbits.wordpress.com/)

# Background and Programming Skills
I am Manoj Kumar, a Mechanical sophomore enrolled in Birla Institute of Technology and Science- Pilani, Goa. My fields of interests include Graphical User Interfacing (using PyQt4 primarily), Fluid Mechanics and Applied Thermodynamics. My first tryst with python came in my freshman year, where I tried rewriting the programming assignments given in C, in python. From then on, I've used python for all my mechanical projects as well, the most important of them being

1. [https://github.com/Manoj-Kumar-S/Thermo](https://github.com/Manoj-Kumar-S/Thermo) - This is a script that outputs other properties of steam when Temperature and Pressure are given.

2. [https://github.com/Manoj-Kumar-S/Rk4-Polynomials](https://github.com/Manoj-Kumar-S/Rk4-Polynomials) - A script to find the solutions to a differential equation at a particular point **numerically** . 

A few of my other projects can be seen at [https://github.com/Manoj-Kumar-S](https://github.com/Manoj-Kumar-S) and my blog [http://manojbits.wordpress.com/](http://manojbits.wordpress.com/) where I put up posts on them regularly. I work on a Ubuntu 12.04 machine using gedit / geany as my principal text editor. I've also been using git seriously for around a year right now, and I believe I have mastered the basics.

# Contributions to sympy
I have been working with the ode solver of sympy for quite some time now, and I've made the following contributions.

* Enhancement to solving exact differential equations - [Pull1823](https://github.com/sympy/sympy/pull/1823)
* Solving differential equations that can be reduced to separable form - [Pull1883](https://github.com/sympy/sympy/pull/1883)
* Almost linear differential equations - [Pull1864](https://github.com/sympy/sympy/pull/1864)
* Direct Derivatives[WIP] - [Pull1814](https://github.com/sympy/sympy/pull/1814)
* Bug fixes include [Pull1878](https://github.com/sympy/sympy/pull/1878) , [Pull1803](https://github.com/sympy/sympy/pull/1803) (My first PR), [Pull1835](https://github.com/sympy/sympy/pull/1835).

# Project Idea

## Abstract

The current ODE solver in sympy was the work started by Aaron Meurer as his GSoC Project in 2009. The ODE solver though robust, has a good number of possible features that can be added. My project proposal would be dealing with the implementation of two of these features.

* **Solving non classifiable first order ODE using Lie Groups**

The ode module has support for solving first order differential equations that can be classified as separable, linear, Bernoulli, Ricatti, exact, homogeneous, almost-linear(added by me), separable-reduced(added by me), and linear coefficients(will be added by me soon). By the end of my project, the ode solver would be able to solve first order differential equations, which cannot be classified into any of the above mentioned categories.

* **Series Solutions to Second Order Differential Equations**

At present, second order differential equations having constant coefficients and Liouville ODE's can be solved. One of the most powerful methods that can be used to solve other second order ODE's would be the power series method where the solution is expressed in the form of a power series.

## Inspiration

My project proposal idea, is partly inspired by a course that I had taken last semester which involved differential equations, and I discovered that I had liked it very much and also partly by the fact that all my work in sympy has been in the differential equation field.

The di






















  





 
