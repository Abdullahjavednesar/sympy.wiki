#### `This proposal is still in progress`

## About Me

I am Jigar Mistry, a final year undergraduate at U.V.Patel college of engineering, Ganpat University, kherva, Gujarat, India. I am pursuing a degree in Computer Engineering

**Name:** Jigar Mistry

**Email:** jigarmistry24@gmail.com

**Google Code:** jigarmistry24@gmail.com

**Github:** jigarmistry

**IRC:** jigar1

##Programming Background and Skills
I am python lover and comfortable with python and php.I use ubuntu and windows as my work machine.I have knowledge of javascript and haskell languages.I use notepad++ as my text-editor.
####Python
For over three years now I have been coding in python.Python is my primary scripting language.I used python in my project.In that project i used Django web framework.Currently i am developing one application that is totally in python.
####Nympy
I am quite familiar with numpy and used numpy in my project.
####Sympy
For over six months now I have been using sympy and code in sympy.Now i know most of sympy's modules very well and also understand the coding style and logic of most of modules.Karr algorithm to be implemented in `Concrete module` of sympy so i understand the coding and idea behind that module.
####Git
I have been using git over one year.Now i am familiar with many commands of git and use it.
####Other
I comfortable with many more libraries and modules in python like Whoosh,flask web framework,web2py,scipy and some graphics libraries.

##The Project
###Why this project?
Currently sympy has one gosper algorithm in which we have methods for computing sums of expressions and other things.Now point is summations of hypergeometric type and more classes of expressions, like harmonic numbers etc.For this point we used karr's algorithm and implement this in sympy.

###Theory and Implementation details
####Introduction:
Karr's algorithm is, in a sense, the summation counterpart of Risch's algorithm for indenite integration.
Karr developed an algorithm for indenite summation based on the theory of difference fields.The karr's algorithm is generalized so that linear dierence equations of any order can be solved.

####Summation in finite terms:<br>![Summation in finite terms](http://i.imgur.com/F06yl0r.jpg?1)
####Karr's Algorithm:<br><br>![karr's algorithm](http://i.imgur.com/hIEeVFa.jpg?2)
####Example :<br><br>![Example](http://i.imgur.com/1OROCZp.jpg?1)
#### Karr's algorithm implementation:
<br>![first example](http://i.imgur.com/AaflyMe.jpg)
<br>The functions `DefineSum and DefineProduct` are used to define sums and products.
There are several other functions available, like `DefineHNumber, DefineBinomial or`
`DefinePower to define harmonic numbers, binomials or powers`. Additionally, various
functions are provided to introduce new objects.<br>
Karr’s algorithm is applied to the summation problem by calling the function
KReduce.<br>
<br>![third example](http://i.imgur.com/5oO4gd0.jpg?1)

####Indefinite summation and first order linear difference equations:
*A difference field for the problem<br>
*A first order difference equation<br>
*The closed form<br>
####Difference field extensions:
#####Some Examples:<br>

<br>![second example](http://i.imgur.com/LQ1IS6l.jpg?1)<br>
<br>![example1](http://i.imgur.com/8Ga5qqs.jpg?1)<br>
<br>![example2](http://i.imgur.com/3qcT5VG.jpg?1)<br>
<br>![example3](http://i.imgur.com/2EA4HOQ.jpg?1)<br>
<br>![example4](http://i.imgur.com/aFW1FqS.jpg?1)<br>
<br>![example5](http://i.imgur.com/YIUVIaP.jpg?1)<br>
#####Functions to be implement:<br>
`DefineSum`<br>
`DefineProduct`<br>
`DefineHNumber`<br>
`DefineBinomial`<br>
`DefinePower`<br>
`KReduce`<br>
`Simplify`<br>

##Timeline
I think there are 12-13 weeks for coding.So i will start my coding with implementing the basic functions for karr algorithm.<br>
After each function implementation i will send PR and write test cases for that function and also documentation to understand that function.<br>


##For Sympy:
####Issues reported and working on:
[problem in documentation of mpmath](https://github.com/sympy/sympy/issues/7273)[#7273]<br>

[change the line number 41 to solve problem of generating doc in python3 in doc/ext/numpydoc.py] (https://github.com/sympy/sympy/issues/7243)[#7243]<br>

[preview() function give error](https://github.com/sympy/sympy/issues/7266)[#7266]

[Change name of ga.rst to gal.rst and update index.rst](https://github.com/sympy/sympy/issues/7265)[#7265]

[In http://live.sympy.org/ page](https://github.com/sympy/sympy/issues/7261)[#7261]

[N(Max(0.0, n + m)) returns Max(1.0, n + m)](https://github.com/sympy/sympy/issues/7233)[#7233]

[Add link for Sympy Gamma](https://github.com/sympy/sympy.github.com/pull/73)[#73]

####Issues related to Concrete module:
[Product().doit().simplify() raises OverflowError: cannot convert float infinity to integer](https://github.com/sympy/sympy/issues/7137)[#7137 ]<br><br>
[Product(1 - 1/(2*k)**2, (k,1,oo)).doit() returns nan](https://github.com/sympy/sympy/issues/7136)[#7136]<br><br>
[Summation by parts](https://github.com/sympy/sympy/issues/5450)[#5450]


##References:
[1] "An Implementation of Karr's Summation Algorithm in Mathematica" by Carsten Schneider<br>
[2] "A=B" by Marko Petkovsek, Herbert S. Wilf, Doron Zeilberger<br>
[3] "Symbolic Summation with Radical Expressions" by Manuel Kauers and Carsten Schneider<br>
[4] Manuel Kauers, webpage: http://www.risc.jku.at/home/mkauers<br>
[5] arsten Schneider, webpage: http://www.risc.jku.at/people/cschneid<br>
[6] "Algorithmen für mehrfache Summen", by Torsten Sprenger<br>
[7] F. Chyzak and B. Salvy. Non-commutative elimination in ore algebras
proves multivariate identities. J. Symbolic Computation, 26(2):187–227,
1998.<br>
[8] R. M. Cohn. Difference Algebra. Interscience Publishers, John Wiley &
Sons, 1965.<br>
[9] C. Schneider. An implementation of Karr’s summation algorithm in Mathematica.
Technical Report SFB 99-15, Johannes Kepler University Linz,
August 1999.<br>
[10] D. Zeilberger. A fast algorithm for proving terminating hypergeometric
identities. Discr. Math., 80:207–211, 1990.<br>
[11] M. Fulmek and C. Krattenthaler. The number of rhombus tilings of a
symmetric hexagon which contains a xed rhombus on the symmetric axis,
II. European Journal of Combinatorics, 1999. to appear.