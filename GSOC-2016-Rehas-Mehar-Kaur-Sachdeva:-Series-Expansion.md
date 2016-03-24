About Me
========

> Name: 
>
> :   <span>Rehas Mehar Kaur Sachdeva</span>
>
> Institute: 
>
> :   <span>International Institute of Information Technology,
>     Hyderabad, India</span>
>
> Email: 
>
> :   <span>[](mailto:aquannie@gmail.com)</span>
>
> Github: 
>
> :   <span><https://github.com/rehassachdeva></span>
>
> Blog: 
>
> :   <span><https://rehassachdeva.wordpress.com></span>
>
> Country of residence: 
>
> :   <span>India</span>
>
> Timezone: 
>
> :   <span>IST (GMT +5:30)</span>
>
I am currently pursuing **Bachelor of Technology in Computer Science and
Engineering** (Sophomore year). I have always been driven by the
curiosity about the possibilities of science and technology and have had
this drive in me to solve problems and challenges. From making world
high scores in my favorite computer games, to solving tough mathematical
puzzles on my own in my early teens, to now being exposed to interesting
research problems in college, to learning new algorithms, technologies
and programming my heart out at competitive coding platforms all
interests me. But **mathematical problem-solving brings a wave of
exhilaration** I can’t explain. The **powers of SymPy fascinate me and I
really want to learn more and add more to the list.**

Programming Background {#programming-background .unnumbered}
----------------------

**Languages and technologies:** I have been programming for the last two
years, and have experience of 1 year of programming in python. I also
code well in C, C++ and know Matlab, Web2py, OpenGL 3, HTML, CSS and JS.
I use git for version control. **Platform and Editors:** I work on
Ubuntu 15.10 with vim as my primary editor. I like vim because it is
fast, versatile, neat and has great command-set and plugin support. I
also use Sublime Text 3 because of its ease of use.

Projects {#projects .unnumbered}
--------

> <span>[](https://github.com/rehassachdeva/Ultimate-Tic-Tac-Toe-Bot)</span> -
> A weighted features heuristic based AI with search depth 4-7 for a
> variation of the original Ultimate Tic Tac Toe game, developed in
> Python.
>
> <span>[](https://github.com/rehassachdeva/Aarogya)</span> - A Web2py
> Project for the healthcare centre (Aarogya) at IIIT Hyderabad.
>
> <span>[](https://github.com/rehassachdeva/DonkeyKong)</span> - A game
> written in Python based on the original Donkey Kong game.
>
> <span>[](https://github.com/rehassachdeva/restaurant_stats)</span> -
> Plots graph between restaurants, costs and ratings for a zomato.com
> page.
>
> <span>[](https://github.com/rehassachdeva/File-Sharing-Protocol)</span> -
> Simple Application Level File Sharing Protocol with support for
> download of files, evaluating checksum and indexed searching.

Other cool games like Angy-Buhdz, Valar-Morghulis-Game are shared on my
[Github](https://github.com/rehassachdeva) page. I have also worked with
Threads, locks and semaphores, C-Shell (with job control, piping extra),
image and audio signal processing in matlab, concurrent merge sort for
(\>4GB) files, perf testing, code review tools for python, UML design
tools, Ruby and Rails etc.

Experience with Python {#experience-with-python .unnumbered}
----------------------

I started programming in Python a year ago and I still get amazed by how
beautiful a language it is (simply by its look and feel). I prefer
Python over C, C++ because of its automatic memory management, ease of
programming with OOP concepts, ease of shallow copy, the fact that it’s
easily extensible with and embeddable in C, C++. Also its huge Library
support is amazing. The most advanced libraries I have used are SymPy,
NumPy, Matplotlib and Pygame.

Experience with SymPy {#experience-with-sympy .unnumbered}
---------------------

I started using SymPy in February-end this year and to be honest, I
still have a long way to go to have explored it enough. I love the fact
that it is effortless in the sense that we can just write like we do on
paper. The fact that a complicated differential equation or a complex
integral can be solved just like that:

``` {.python}
  >>> dsolve(f(x).diff(x, 2) + 2*f(x).diff(x) - sin(x), f(x))
```

$$f{\left (x \right )} = C_{1} + C_{2} e^{- 2 x} - \frac{1}{5} \sin{\left (x \right )} - \frac{2}{5} \cos{\left (x \right )}$$

is amazing. It essentially liberates one to to focus on the application
of the formulation and not worry about solving it.

Contributions {#contributions .unnumbered}
-------------

### Merged PR’s {#merged-prs .unnumbered}

-   <span>[10883](https://github.com/sympy/sympy/pull/10883)</span> -
    Made limit work with binomial expression.

The Project
===========

In this section I will detail my vision for what all I want to achieve
in this project. I expect this structure to be considerably enhanced
under the guidance of my mentor.

Series
------

SymPy has <span>|rs~s~eries|</span> which makes use of the efficient
representation and operations of sparse polynomials for very fast
multivariate series manipulations. This project would extend it to work
for all functions. The long-term goal is to make it the default series
expansion in SymPy. Some things to be implemented are:
* rs_series_inversion
will be extended to support cases with constant
term in series.
* rs_series_reversion
will be extended to support puiseux series.
* Univariate series expansion of the nth root will be extended to support
cases with constant term in series.
* Implementation of
rs_log
is incomplete. Extend it for cases with no
constant term.
* Series expansion of principal branch of Lambert W function is not
implemented for case where polynomials have constant term in series
variables. Similarly for arcsine.
* Hadamard exponentiation will be extended for non-rational domains.
* Efficiency will be improved by using
_parallel_dict_from_expr
and
not sring

Improvements to formal power series
-----------------------------------

Improvements to limits
----------------------

Better support for Order term arithmetic
----------------------------------------

Asymptotic series
-----------------

Road-map
========

Since my summer vacation starts by the first week of May, I plan to
utilise the period before coding phase to get a clear design of what
needs to be done and make sure I’m acquainted with all the necessary
concepts. I will not be available for two-four separate days in July
(travelling). Apart from this I have no prior commitments. I will be
able to devote 40-45 hrs a week.

Community Bonding Period
------------------------

-   Discuss any doubts about the project with my mentor.

-   Get more acquainted with Sympy’s codebase by reading, playing around
    more with the code and fixing issues.

-   Read the below listed references in further detail.

Coding Period
-------------

-   Improve <span>|rs~s~eries|</span> expansions (First week of June)

-   Improvements to formal power series (Third week of June)

-   Improvements to limits. (First week of July)

-   Better support for Order term arithmetic (Third week of July)

-   Asymptotic series (Second week of August)

-   One buffer week for any unexpected delays (or more enhancements)

Post GSoC
---------

I’m sure that after a six month long attachment with SymPy, it will
become more of a perpetual habit to contribute to SymPy in every way I
can. I would love to look at other modules of SymPy that I may not
directly interact with during this project. I also hope this period will
provide enough experience to think beyond and bring in new ideas of
enhancing SymPy’s abilities.

<span>6</span> Wolfram Research, `Mathematica`\
<http://www.wolfram.com/mathematica> “Formal Power Series” by Dominik
Gruntz and Wolfram Koepf “A New Algorithm Computing for Asymptotic
Series” by Dominik Gruntz “Computing limits of Sequences” by Manuel
Kauers “Symbolic Asymptotics: Functions of Two Variables, Implicit
Functions” by Bruno Savly and John Shackell “Symbolic Asymptotics:
Multiseries of Inverse Functions” by Bruno Savly and John Shackell