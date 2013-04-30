# About Me

Name        : Thilina Rathnayake

University  : University of Moratuwa, Sri Lanka.

Email       : thilinarmtb@gmail.com

Github      : thilinarmtb

IRC         : thilinarmtb on freenode

I am a 2nd year undergraduate in Computer Science and Engineering
Department. My semester 4 examinations are about to start in mid May and end
on the first week in June. During this period, amount of time I am able to spend
on this project will be limited. With the end of the examinations I will be able to
spend most of my time (Nearly 12-16 hrs per day) on this project.I like to continue 
contributing to Sympy on this project and other interesting projects.

# Background

I have been programming for about five years now. I started with C, then learned
C++, Java, C# and finally python. I have also done a wee bit of web programming
with PHP. At present, I heavily use C++ and python. Eclipse, CodeBlocks, and
IDLE are my favourite IDEs and used them under Ubuntu in my earlier projects,
but about a year ago, I switched to Fedora. I occasionally run Windows on
Oracle VM to do C# programming. As for my programming experience, I have
created an Apparel Management system with Java for the OOSD (Object
Oriented Software Design) module and a GIS (Geographical Information System)
for my OOP module. I have competed in IEEEXtreme competition and used C++
and Python in solving problems.

I have been using python for problem solving. I also use scikit-learn for kaggle
competitions with numpy and scipy. My favourite feature in python is that it's
simplicity. Anyone could learn python easily and quickly. I love the map()
function, it makes code shorter and sweeter. I like solve_congruence function in
Sympy.

Ex: To find the number which is 2 mod 3, 3 mod 4 and 4 mod 5,

`from sympy.ntheory.modular import solve_congruence`

`solve_congruence((2, 3), (3, 4), (4, 5))`

I have used git to push my patch for [issue 3562](https://github.com/sympy/sympy/pull/2024).

# Project

I would like to work on creating a Diophantine Equation (DE) module for Sympy.
Currently, Wolfram Alpha provides integer solutions if an equation has them.
I participated in IMO(International Mathematical Olympiad) 2007 and have an
honourable mention. I was introduced to Diophantine Equations (DE) in the
training sessions for IMO and I have always found them interesting ever since.
I love number theory and as a consequence, DEs. I think I have an enough
mathematical background to succeed with this project.

# Deliverables

A module for solving DEs will be implemented. As a start I hope to solve the following
5 classical DEs which are found most frequently. Module will be implemented very
similar to the ODE module so that adding solutions to the new types of equations and
updating/ improving solutions will be easy.

### 1. `a1x1 + a2x2 + a3x3  + ...+ anxn = b` (Linear diophantine equation)

Here a1, a2, ... an and b are constants. If solvable (there is a condition to
determine this), solving this equation means expressing any two variables using
other variables and an arbitrary integer m. i.e. solution is given by,

`x1 = x1,  x2 = x2, ... xn-2 = xn-2,  xn-1 = f( x1, x2, ... xn-2, m), xn = g( x1, x2, ... xn-2, m)`

Here, `f` and `g` are functions to be determined.

### 2. `x1**2 + x2**2 + x3**2 + ... xn**2 = k`

Here `k` is a nonnegative constant. There will be a number of solutions depending
on n and k. Solving this means assigning constants  `a1, a2, ... an` to `xi`'s
respectively.                  

### 3. `x1**2 + x2**2 + x3**2 + ... xn**2 = xn+1**2` (extension of Pythogorean equation)

Solving this is pretty standard. All the solutions can be given as,


`x1 = m1**2 + m2**2 + m3**2 + ... mn-1**2- mn**2`

`x2 =  2m1mn`

`:`

`:`

`xn =  2mn-1mn`

`xn+1 = m1**2 + m2**2 + m3**2 + ... mn-1**2+ mn**2`

where `mi`'s are arbitrary integers.

### 4. `x**2 + axy + y**2 = z**2`

Here `a` is a constant. If `z` is a variable, a general solution can be given to this equation
using a and three arbitrary integers. If `z` is a constant actual solutions can be given
(If they exist).

### 5. `x**2 - Dy**2 = m**2`  (Pell's equation)  

Here `D` and `m` are constants. This has either no solution or infinitely many solutions
depending on `D` is a perfect square or not. `ax**2 - by**2 = 1` and
`ax**2 + bxy + cy**2 + dx + ey + f = 0` can also be solved with the light of Pell's equation.

# Plan

Sympy’s ODE module gives a huge insight on how the solving process for the
DEs should be implemented. The method given there is almost identical to this
particular scenario except for the fact that we are dealing with DE instead of ODEs.
Here is a rough description of what I am going to do.

Implement a function, `diop_solve()` which would take a diophantine equation
in the form `f(x, y, z, ..) = 0` and solve it. Solution will be  based on the type of the DE
passed to the function. To determine the type of a DE, another function `classify_diop()`
will be implemented. `classify_diop()` will return one of the elements in `alltypes` list
which contains the currently solved equation types. The return value of `classify_diop()`
will be used to call the function which can solve the DEs of that type.

Below is a very simplified pseudo code for the above procedure.

alltypes = (“linear”, “pell”, “pythogorean”, …..)

diop_solve(eq):

    type = classify_diop(eq)

    # various types of validation will be done here

    solv_func = globals()[ ‘diop_’ + type]

    solv_func(eq)

classify_diop(eq):
   
    “””

    Matching eq with currently solved equations takes place here.

    This will return the type of DE and information that was found

    during matching which will be helpful in solving equation.

    eg: linear, quadratic, pell … etc.

    “””

diop_linear(eq):

    “”” This will solve linear DEs. “””

diop_pell(eq):

    “”” This will solve pell equations. “””
:

:

Here `diop_solve()`, `classify_diop()` and other functions are demonstrated as taking one
argument although they would take multiple arguments as in ODE module.
Adding a solution to a new type of equation can be implemente as in ODE module.

First, a type name to that particular type of equation must be selected and added to the
`alltype` list. Then add an expression to match that type of equations in `classify_diop()`.
Next the solution should be implemented in a function, `diop_<type name>()`.

# Tentative Schedule

I hope to follow the following schedule loosely.

Week 1 - 4:  Work on classification function and helper functions
             that have to be implemented. Write Matching expressions for the equation types.

Week 5: Solve the General Pythogorean equation. (3rd on the Deliverables)

Week 6 - 7: Solve the Quadratic Diophantine equation (4th on the Deliverables)

Week 8: Solve the General Pythogorean equation with a constant on the right. (2nd on the Deliverables)

Week 9 - 10: Solve linear Diophantine equation.

Week 11 - 12: Solve Pell’s Equation.

Week 13 - 14: Solving equations which can be solved using Pell’s equation.

Here the first 4 weeks are devoted to implement the common functionalities required by all
the equations. After solving General Pythogorean equation(GPE) and Quadratic DE it will be
easier to solve GPE with a constant on right. So only a week has been allocated for it.
Tests will be done in parallel with the coding of the project.

# References

[1] An Introduction to Diophantine Equations,  Andreescu, Titu, Andrica, Dorin, Cucurezeanu, Ion                                              

[2] http://mathworld.wolfram.com/DiophantineEquation.html

[3] http://en.wikipedia.org/wiki/Diophantine_equation

