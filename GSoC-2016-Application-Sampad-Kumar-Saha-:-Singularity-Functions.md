# About Me

## Basic Information

**Name:** Sampad Kumar Saha<br/>
**University:** [Indian Institute of Technology, Kharagpur](http://en.wikipedia.org/wiki/Indian_Institute_of_Technology_Kharagpur)<br/>
**Major:** Mathematics and Computing<br/>
**Email:** sampadsaha5@gmail.com<br/>
**IRC:** sampadsaha5<br/>
**Github:** [sampadsaha5](https://www.github.com/sampadsaha5)<br/>
**Blog:** TODO<br/>
**Timezone:** IST (UTC +5:30)<br/>

## Personal Background 

My name is Sampad Kumar Saha, a second year undergraduate student at IIT Kharagpur, India. I am pursuing a degree in Mathematics and Computing. I was very much interested in learning Mathematics since my high schools. After joining the university,I got the exposed towards the field of Computer Science. I have taken courses like Probability and Statistics, Discrete Mathematics, Advanced Engineering Mathematics, Numerical Methods ,Mechanics of Materials, Programming and Data Stuctures and Design and Analysis of algorithm.

# Programming Details  

## Platform

I am using Ubuntu 14.04 LTS as an operating system and Sublime Text as my primary text editor with some really cool plugins such as DocBlockr, Emmet which really help me to write programs faster. Its multi-edit feature really assit me to search or edit anything quite easily. I am quite familiar with the concept of version control system and have been using Git and GitHub since quite some time and have enough knowledge to carry out the project successfully.   

## Experience  

I started learning programming about two years ago with the C language. Then I got introduced to Web Development and have developed some basic web applications.   
* [Web-Plotter](https://github.com/sampadsaha5/Sudoku)
* [Sudoku](https://github.com/sampadsaha5/Web-Plotter)<br/>
  
For nearly one year I have started learning object oriented programming and then I got to know about python for being the most widely used high-level, general-purpose scripting language. Its dynamic type system and its pretty cool syntax allows me to express concepts in fewer lines of code.


## Contribution to Sympy

I was introduced to Sympy by Abinash Meher. I have started contributing to Sympy by fixing easy-to-fix bugs. I have been learning a lot from this great community. Sympy has smooth transition between symbolic and numeric world. Sympy objects can be easily used to create symbolic mathematical expressions to compute limits, integrals, derivatives and to solve equations very efficiently. Its large number of modules provides succor to tackle almost every mathematical problems.   
 
Here is the [link](https://github.com/sympy/sympy/pulls?utf8=%E2%9C%93&q=is%3Apr+author%3Asampadsaha5) to all my contributions to Sympy.  

# The Project   

## Overview  

Sympy is a pure python library which provides a full featured computer algebra system in a very comprehensible and easily extensible way. As mentioned in the idea page, Sympy currently lacks a stand-alone Singularity Function module.  
  
We can use `Piecewise` for denoting a Singularity Function but it would be very complicated for the users to handle and perform complex operations using those functions.  

For example : 

* Using `Piecewise`:-

```
In[0] : 3*Piecewise(((x-a)**n,x>=a),(0,x<a)) + 4*Piecewise(((x-k)**n,x>=b),(0,x<b)) - 5*Piecewise(((x-m)**n,x>=c),(0,x<c))  

            ⎛⎧       n            ⎞     ⎛⎧       n            ⎞     ⎛⎧       n            ⎞
            ⎜⎪(x - a)    for x ≥ a⎟     ⎜⎪(x - b)    for x ≥ b⎟     ⎜⎪(x - c)    for x ≥ c⎟
Out[0] :  3⋅⎜⎨                    ⎟ + 4⋅⎜⎨                    ⎟ - 5⋅⎜⎨                    ⎟
            ⎜⎪    0      for x < a⎟     ⎜⎪    0      for x < b⎟     ⎜⎪    0      for x < c⎟
            ⎝⎩                    ⎠     ⎝⎩                    ⎠     ⎝⎩                    ⎠
```
<br/>


* Using `SingularityFunction` (Class to be implement in Singularity Function module) :-


```
In[1] : 3*SingularityFunction(x, a, n)  + 4*SingularityFunction(x, b, n) - 5*SingularityFunction(x, c, n)

                  n            n            n
Out[1] : 3⋅<x - a>  + 4⋅<x - b>  - 5⋅<x - c> 
```
<br/>


`SingularityFunction` would be more handy and simpler to use than `Piecewise`.


My proposal aims to add a module to Sympy to represent a Singularity Function and implement different mathematical operations along with a documentation citing examples of using this module for solving beam bending problems.  
  
 

## Motivation  

Singularity Functions are one of the most important functions which are used in many aspects of science. We use these functions to :  

- Solve beam bending problems in mechanics     
- Circuital analysis in electronic models   
- Synthesizing different waveforms in communication engineering.  

But in all these engineering aspects the use of manual calculations is advocated which is very error prone. Sometimes people use small simple functions and many assumptions to promote manual calculations with ease but by this way the problems becomes an over-simplified models which cannot adequately portray physical systems.  

The best way to tackle this issue would be by implementing a full fledged computer algebra system supporting all the mathematical functionality on Singularity Functions. In this way ,productivity would get significantly increased for solving problems that are more realistic and challenging, by giving more focus to the physical concepts rathen than delegating with the horrendous mathematics involved.    


## Theory  
Singularity functions are a class of discontinuous functions that contain singularities, i.e. they are discontinuous at their singular points.    

Adopting MacAuley’s angle-brackets notation, we can represent a Singularity Function as:

- For `n ≥ 0` : 

``` 
                    ⎧       n           
              n     ⎪(x - a)    for x ≥ a
f(x) = <x - a>   =  ⎨                                          
                    ⎪   0       for x < a
                    ⎩                    
```  

- For `n < 0`:  
```
       n
<x - a>   is not a conventional function.  
It is a distribution or a limit of a sequence of functions.  
```  
  
These functions exhibit strong singular behavior at `x = a`.   
     
For `n < 0` the integer `n` is not an exponent in the usual sense but an index which depicts the singularity strength. It actually characterizes the kind of discontinuity. Otherwise, for non-negetive integers it can be interpreted as an exponent. 

The following are the most widely used Singularity Functions 

- Doublet Function  
```    
            -2
     <x - a>    ≡ Derivative of Dirac Delta Function
```

- DiracDelta Function
```    
            -1
     <x - a>    ≡ Derivative of Step Function
```

- Heaviside Function (Step Function)
```    
                  
            0      ⎧1  for x ≥ a
     <x - a>  =    ⎨
                   ⎩0  for x < a
```

- Ramp Function
```    
            
            1      ⎧x - a   for x ≥ a
     <x - a>   =   ⎨                 
                   ⎩  0     for x < a
```

- Parabolic Ramp Function
```    
                   ⎧       2           
            2      ⎪(x - a)    for x ≥ a
     <x - a>   =   ⎨                                          
                   ⎪   0       for x < a
                   ⎩                    
```

- n-th Order Ramp Function (For `n>=0`)
```    
                   ⎧       n           
            n      ⎪(x - a)    for x ≥ a
     <x - a>   =   ⎨                                          
                   ⎪   0       for x < a
                   ⎩                    
```
 
The Singularity Functions acts as a Mathematical Switch. For `x >= a` the Switch turns ON i.e. `1`  and for `x < a` the Switch turns OFF i.e. `0` . 
  
       
### Integration   
  
Integration of the Singularity Functions for `n ≥ 0` follows the same rule as for the Ordinary Functions but for `n ≤ 0` it follows the rules of the Operational Calculus.
  
```                                          
x                 ⎧       n + 1                                                 
⌠                 ⎪<x - a>          for n ≤ 0
⎮        n        ⎪
⎮ <x - a>   dx =  ⎨       n + 1
⌡                 ⎪<x - a> 
-∞                ⎪─────────────    for n ≥ 0                                    
                  ⎩    n + 1               
```
  
### Differentiation   
  
Differentiation of Singularity Functions exists for only `n > 0` and it follows the same rule as for Ordinary Function.  
  
```
d  ⎛       n⎞               n-1
── ⎜<x - a> ⎟  = n ⋅ <x - a>              For n > 0
dx ⎝        ⎠
```


## The Plan and Prototype  
  
My work can be divided on four phases.  
  
### Phase 1 : Improving the existing Discontinuity Functions   
  
  
   _**TODO**_
   
    
  
### Phase 2 : Implementation of SingularityFunction  

I will be creating a class `SingularityFunction`.  
     
`SingularityFunction` Would be taking a variable `x`, an offset `a`, a power `n` as arguments. 
    
Adding a print function would make it print like:-
   
```
In []  : SingularityFunction(x ,a, n)
Out [] :
       n
<x - a>
```   
  
We have a previously built `DiracDelta` and `Heaviside`. I will  be using both of them to represent a SingularityFunction. A psuedocode is as follows:

```
SingularityFunction(x, a, n):
    if(n = -2):
        # Doublet Function, derivative of DiracDelta Function
        return diff(DiracDelta(x - a))
    if(n = -1):
        # DiracDelta Function
        return DiracDelta(x - a)
    if(n >= 0):
        return (x - a)**n*Heaviside(x - a)
```  
  
Now any Singularity Functions can be generated and printed successfully.  
   
   
_**TODO**_  Simplify, Addition, Derivative, Integration    
   
  
      
### Phase 3 : Implementation of Beam Module using the Singularity Function Module.   
  
Solving Beam Bending Problems using Singularity Functions is one of the important aspects of this project.  
I would like to create an another module `beam_bending` which would be dealing with the beam bending problems only. This module would be utilizing the Singularity Function module.   
  
I would be implementing these classes under the Beam Bending Module.     
  
- **_`Beam`_** : This class would be used to create a Beam object by taking `l` length, `E` Young's Modulus, `I` Moment of Inertia  as inputs. Some of its attributes and methods are :  
  
      - `Length`, `Young's Modulus`, `Moment of Inertia`  : The length, Young's Modulus, Moment of Inertia of the a beam object would be stored respectively.    
    
      - `Apply()`  : This method would be applying the loads, passed as an argument, on the beam objects. It will be using `*args` to take variable number of loads as input . This would store all the applied loads in the form of Singularity Functions by creating object attributes dynamically.  
     
      - `LoadDistribution()` : Using the stored load functions produced by `apply()` method, this method would combine all those load functions into a single expression and will output it as the load distribution function in the form of Singularity Functions.  
  
      - `ShearForce()` : Integrating the `LoadDistribution()` , this method would output the shear force function in the form of Singularity Functions.  
   
      - `BendingMoment()` : Evaluating `-1*integrate(ShearForce())`, this method would output the bending moment function in the form of Singularity Functions.   
   
      - `Slope()` : Evaluating `1/(E*I)*integrate(BendingMoment())`, this method would output the slope function in the form of Singularity Functions.   
   
      - `Deflection()` : Integrating the `Slope()`, this method would output the deflection curve in the form of Singularity Functions.   
   
  
- **_`DistributedLoad`_** : This class would be used to create a distributed load object by taking the starting and ending point along with the value of that applied load as inputs. Attributes of this class will be : 
      - `Start` :   Denoting the starting point of the applied load.
      - `End`   :   Denoting the ending point of the applied load.
      - `Value` :   Denoting the value of the applied load.
  
- **_`Point Load`_** :  This class would be used to create a point load object by taking the exact location and  the value of that applied load as inputs. Attributes of this class will be :
      - `location` : Denoting the exact point on the beam object of the applied load.  
      - `Value`    : Denoting the value of the applied load. 
     
- **_`Moment`_**  : This class would be used to create moment objects by taking the exact location and the value of that applied load as inputs. Attributes of this class will be :
      1. `location` : Used to denote the point on the beam object at which the moment is applied
      2. `Value`    : Storing the amount of moment applied .


The API would look like:-
         
```  
from sympy import Beam, DistributedLoad, PointLoad, Moment    
b = Beam(length = 1, E = 1.87, I = 12)  
Load1 = DistrubutedLoad(start=l/2, end=l, value= -x)  
Load2 = PointLoad(location=l/3, value=60)  
Load3 = Moment(locaton = 1, value = -40)  
b.apply(Load1,Load2,Load3)  
b.loadDistribution    # Outputs the loading function in the form of singularity function  
b.shearForce          # Outputs the Shear Force  Function  
b.bendingMoment       # Outputs the bending Moment Function  
b.slope               # Outputs the Slope Function  
b.deflection          # Outputs the deflection Function  
     
```
    
### Phase 4 : Documenting examples  
  
      
_**TODO**_  

    
# Timeline  

_**TODO**_   

  
# References  

[Enhanced Student Learning in Engineering Courses with CAS Technology](http://cei.ust.hk/files/public/sympo/2007/paper_r13-thomashu.pdf)  
[Beam Deflections by Discontinuity Functions](http://www.colorado.edu/engineering/CAS/courses.d/Structures.d/IAST.Lect12.d/IAST.Lect12.pdf)  
[Singularity Functions](http://www.ce.berkeley.edu/~coby/CE130/sing.pdf)  