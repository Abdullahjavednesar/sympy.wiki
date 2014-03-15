This application is basically a draft. It is meant to convey what my basic proposal is.
# Introducing Myself
I am Shipra Banga and I am pursuing Computer Science Engineering in International Institute Of Information Technology Hyderabad. I am currently in my Sophomore year.

Email : bangashipra@gmail.com

IRC nick : shippy

Github : shiprabanga

# Programming Experience
I am about to finish my second year in IIIT-Hyderabad . Coding and development on versatile platforms constitutes the major half of my programming experience . Something I looked into beyond this was Image Processing and Language Processing.  
I have quite a lot of experience  with python and its multi-faceted libraries. A few I worked with and found interesting are matplotlib,sympy,numpy,nltk,etc . I have previous experience with SVN and am in the process of getting acquainted with all the features git has to offer.

# My Project Idea
The assumptions module is a core part of the CAS system. It basically performs two features . One being that given an expression it records the properties of that expression . Also , it help in inferring results out of the known facts. For instance, given x is positive we can infer that 3*x + 2 will also be positive.
Sympy alread has an assumptions module in existence , however this module needs to be wiped out due to the following issues:

1. Limited expressiveness : 

 For instance, It's impossible to write a handler that says "x is zero or y is zero, but we
 don't know which one when x*y is 0".

2. Hard to extend
 
3. Tightly coupled to the core
 
4. Complicated working  

5. Complicated organisation structure
 

Hence there is a need to wipe out the old assumptions system and bring in the new one.
Work is already in process on the new assumptions module that aims to make the entire computation easy,clean and easier to understand. This new-assump module can be extended to include a vast arena of facts enhancing the functionality of this module. Also, there is a need to organise the work in a way to minimise coupling and overheads.
The first step would obviously be to match the functionality to the old assumptions module that existed.
Listing a few :
- Calculus
- Matrices
- Number Theory
- Order
- Sets

After this , comes the interesting part of organising the module and structuring it. In the past , there have been various attempts on this wiping out of the existing old assumptions system . I plan to use my free time in the summer in finally completing this major work.

# Contribution

### Merged :
[Replacing all asserts in code with if-else constructs and raising apt exceptions](https://github.com/sympy/sympy/pull/2655)
### Closed :
[Building Interactive Interface For Sympy](https://github.com/sympy/sympy/pull/2762)
### Unmerged :
[Simplify should call doit() on all instances](https://github.com/sympy/sympy/pull/2936)

## Contribution To New-Assumptions Module
### Merged
[New Fact added Real*Imaginary = Imaginary](https://github.com/asmeurer/sympy/pull/54)

[All Args are real implies that multiplication and addition of args is also real](https://github.com/asmeurer/sympy/pull/55)

# Tentative Schedule
 
### First Part : Bringing the newassump module up to speed with the old-assumptions module

**week 1** : Add basic facts in ntheory

**week 2** : Add basic facts regarding sets,matrices

**week 3** : Add basic facts regarding calculus

**week 4** : Fix issues and do functional testing

**week 5** : Restructuring the code in the form of modules for better understanding

### Second Part : Making the new-assump module more efficient 

**week 6** : Organisation of the code to reduce coupling with core 

**week 7+8** : Organisation of the fact registry and how its accessed in order to reduce time - overhead

### Third Part : Making the final switch

**week 9** : Replacing the old module with new assump module

**week 10** : Refactoring the dependent modules to work on the new-assump module

**week 11**: Integrated testing and load testing of the module and fixing issues

**week 12** : Work on performance and improve efficiency
 
### The End

**week 13+14** : Documentation and Evaluation

## Implementation Details :
The main aim of this project is to build the new-assump module , replace the old assumptions module with this without affecting the functionality of the system. 

The new-assump ( work in progress at #2508) module currently uses a system of predicate and args to evaluate the predicate on the arguments and return True or False . This makes computation easier and also makes extending it possible.

Generally how this works is from the entire set of facts that are known , by forward chaining on facts we obtain more facts. For instance,

X is an integer >> X is real

The fact system works on the principle of known facts that will always stand true . 
For instance, Multiplication of two positive numbers will always give a positive number.

This in code will be implemented as 
<(Mul, Implies(AllArgs(Q.positive), Q.positive))>

So to sum it all up, there are three basic components :
1. My Query :
<from sympy.assumptions.newask import newask 
 newask(Q.real(x*y),Q.real(x) & Q.real(y))
 True >

### First Part : Making it up to speed with old assumptions
My plan on Implementation would be to work in an organised fashion and implement facts one by one on ntheory,Calculus,matrices,etc. 
Ntheory would constitute including facts about prime/composite,even/odd,real/imaginary numbers. 
Calculus would constitute including facts about bounded/unbounded nature of functions,monotonic nature,continuous nature,differentiability,etc. 
Matrices would include facts about symmetric matrices,zero matrices,transpose of a matrix,etc. 
Similarly, module by module, facts need to be implemented and added to extend the functionality of the newassumptions module and wipe out the previous one that existed. 

### Second Part : Organising the Module

Proposed Structure :
* Main Code :
 
 Get input expression
 Get all relevant facts for the expression
 Evaluate the expression using these relevant facts in a predicate and arg format

* Organisation :

 Module composing of all the facts that can be inferred which are organised in the form of modules.
 In general, these can be divided into two sub-modules:
 * Ones that use the core facts. These are ntheory , sets, order.
 * Ones that do not use the core facts . This includes matrices.
 This will reduce the existent tight coupling with the core module of sympy.
 
 Also, the fact registry now is basically implemented as a huge group of facts that are referred to solve the expressions. There is a need to organise the fact registry also.

In this case, if we are evaluating an expression for real numbers only the fact registry related to real numbers will be accessed. This will reduce the time taken to evaluate expressions.

### Third Part : Making The Final Switch
The old assumptions module needs to be completely wiped out and be replaced with the new one . For this all the dependencies in the system need to be resolved.
For instance, the sets, the logic module, the physics quantization module,etc  are dependent on the assumptions module. So modifications have to be made such that these modules work with the new assumptions structure also. 
Once done with this, the final part would be to document the new module in a detailed manner and evaluate it and solve issues. 

# References  
1. Tom Bachmann's Proposal

(https://github.com/sympy/sympy/wiki/GSoC-2013-Application-Tom-Bachmann%3A-Removing-the-old-assumptions-module)

2. Work going on at #2508

(https://github.com/sympy/sympy/pull/2508)

3. The old assumptions module

(https://github.com/sympy/sympy/tree/master/sympy/assumptions)

# Disclaimers

I will devote my full time and energy throughout the timeline in order to accomplish what I propose here. I plan on being an active contributor even after GSOC ends and contributing to the organisation in whichever way I can.              