============================================
 Implementing the Risch Algorithm in SymPy
============================================

Background
----------
My name is Michael Mueller and I am currently a second-year student at Brown University, studying mathematics and computer science. My mathematical coursework (current or previous) includes abstract algebra, Galois theory/representation theory, single-variable analysis and analysis in several variables, complex analysis, and number theory; my computer science coursework includes courses in algorithms, randomized algorithms, and systems programming.

Last summer, I participated in GSOC with AstroPy (http://www.astropy.org/), a Python library dedicated to astronomy. I worked on implementing table indexing for the main tabular data structure in AstroPy, as well as related functionality. The year before, I also participated in GSOC with Astropy and completed a project to write an optimized C/Cython engine for ``io.ascii`` based on the approach used by Pandas for ``read_csv``. My blog from both summers is viewable at http://muellergsoc.blogspot.com/ and a couple of the primary pull requests involved are at https://github.com/astropy/astropy/pull/2716 and https://github.com/astropy/astropy/pull/3915/files. My mentors were Tom Aldcroft, Erik Bray, and Michael Droettboom.

In addition to math and programming, I enjoy running, reading, and playing or listening to music in my spare time.

Programming Information
-----------------------
I run Ubuntu Linux on my laptop, and my preferred editors generally vary by language. For standard text editing and programming in C++, I use emacs. However, I use Eclipse for Java projects and in Python will use either emacs or occasionally IDLE. Although emacs has a bit of a learning curve, I find it very useful as an editor because its numerous commands and macros allow for faster and more powerful editing.

My programming background extends back to 7th grade, when I discovered MIT’s educational programming tool Scratch. After playing around with Scratch and reading more about programming, I used online tutorials to teach myself Java. From making small computer games with friends to trying out programming challenges like Project Euler and Code Golf, I then continued to immerse myself in the world of programming and soon picked up experience with C++ and Python. Since then, I have continued to enjoy programming recreationally. While I haven’t often worked on large programming projects, one project I particularly enjoyed working on was the creation of an OpenGL-based 3D engine in C++ (viewable at https://github.com/amras1/opengl-engine). This project was exciting to work on because it involved learning about graphics programming, which contains interesting mathematical underpinnings (such as matrix transformations and quaternions). I also incorporated simple models of mathematical and physical phenomena in the engine, such as Lindenmayer systems (or L-systems), which allow for the rendering of fractal patterns which imitate such natural objects as plants, and particle systems, which can be used to create interesting effects like fireworks or the flow of a water fountain. Although I didn’t implement very advanced versions of these effects, I enjoyed discovering new intersections between math, physics, and programming. These intricate relationships continue to excite me, and I hope to explore the applications of computer science to other fields in the future. I have also previously worked on an extensible zombie apocalypse text adventure game, which may be viewed at https://github.com/amras1/zombie-text-adventure.

I have been using Python in particular for about four years, and I find it very useful as a language whenever high-level programming is appropriate. Although there is somewhat of a performance hit in using Python compared to more mid-level languages like C or C++, its ease of use and natural syntax have allowed me to program more quickly and with less propensity for error. I particularly enjoy the most distinctive, or “Pythonic”, aspects of Python, such as list comprehensions, generators, and lambda expressions. In fact, I’ve often found that when I return to C++ or Java after using Python for a while, I become annoyed at having to translate one of these features into a more cumbersome syntax. In my opinion, Python’s most useful language feature is the existence of iterables and functions relating to them. ``for i, elem in enumerate(elem_set): foo(elem, i)`` is far clearer and easier to use than the C++ equivalent ``for (std::set<int>::iterator it = elem_set.begin(); it != elem_set.end(); ++it) { foo(*it, it - elem_set.begin()); }`` and standard library functions like ``map()`` and ``zip()`` make it much simpler to operate on elements of a container.

I am fairly comfortable with Cython and git. For a patch contributed to SymPy, see https://github.com/sympy/sympy/pull/10889, which fixed a LaTeX printing issue for commutators.

Project Details
---------------
Abstract
--------
Integral calculus is a highly important branch of mathematics that has wide-reaching applications to physics, engineering, statistics, and many other fields. However, symbolic integration is often difficult or impossible to do by hand, even for relatively simple functions, and necessary steps in indefinite integration often exceed the scope of elementary integration techniques. The general approach in SciPy is to use the Risch-Norman algorithm, which is efficient from a time perspective but may fail to compute antiderivatives in certain cases. The goal of my project will be to complete a SciPy implementation of the Risch algorithm, a more powerful procedure that determines whether an integrable function has an elementary antiderivative, and if so, computes the antiderivative.

Description
-----------
 The Risch algorithm allows for symbolic integration of elementary functions, i.e. functions which can be constructed from exponentials, logarithms, constants, and solutions to algebraic equations by a series of arithmetic operations. Not all integrable functions are elementary; for example, the error function

![](http://i.imgur.com/0uPbc7u.png)

is a non-elementary function. Despite the fact that not certain functions are non-elementary, a large fraction of functions encountered in practice are elementary and thus the Risch algorithm can efficiently answer the question of anti-differentiability for a broad class of input functions.

There is an important distinction to make for the Risch algorithm, between *algebraic* and *transcendental* functions. An algebraic function is one that can be written as the root of a polynomial equation, while a transcendental function is one that cannot. For example, algebraic functions include those involving nth roots, since the function f(x)=x^(1/n) is a root of the polynomial f(x)^n-x=0. Transcendental functions, on the other hand, include the logarithm and the exponential map. For this project I will at first focus on finishing the implementation of the Risch algorithm for transcendental functions, which began with Chetna Gupta's previous GSOC work in 2013 (see https://geekiology.wordpress.com/ and a discussion about the current state of the Risch algorithm in SymPy at https://groups.google.com/forum/#!msg/sympy/bYHtVOmKEFs/UZoyDX81eP4J). The case of the Risch Algorithm for transcendental functions is simpler than the algebraic case, and is covered in the textbook *Symbolic Integration I: Transcendental Functions* by Manuel Bronstein (http://www.amazon.com/Symbolic-Integration-Transcendental-Computation-Mathematics/dp/3540214933). Thus, I will depend on this textbook significantly for catching up to speed on the relevant differential algebra and for general understanding of the Risch algorithm.

Roughly speaking I plan to work in three stages: first I will address the work done so far on the Risch algorithm for transcendental functions, completing the progress in the involved pull requests (see here: https://github.com/sympy/sympy/pull/2184) and otherwise finishing what has not been completed. Second, I will work on new subalgorithms for the Risch algorithm that have not yet been worked on SymPy, and which are necessary to connect Risch work to the SymPy integrator. Finally, I will work on the case of the Risch algorithm for algebraic functions, which should be challenging but will increase further the scope of integration in Sympy. Other additional cases might be covered as well, such as integrating non-elementary functions like the error function described above.

Timeline
--------
***Community bonding period (April 22 - May 22)***

I will read through relevant portions of Bronstein's textbook *Symbolic Integration I: Transcendental Functions*, which describes the theory involved in the Risch algorithm.

***Weeks 1-2 (May 30 - June 5)***

For these two weeks, I will work on the algorithms written by Chetna Gupta in 2013, completing any unfinished work and incorporating these results in a framework that will be conducive to future work. This will include completing the pull requests currently on GitHub (see https://github.com/sympy/sympy/pulls/cheatiiit), and fixing merge issues in addition to actual functionality.

***Weeks 3-4 (June 13 - June 19)***

Refactor existing code where necessary or beneficial. Write an extensive test suite to ensure that code runs as expected, and also improve and write new documentation for Risch-related algorithms both for future reference and as an initial explanation of the algorithm's operation to broad users.

***Weeks 5-6 (June 27 - July 3)***

Implement new subalgorithms for parts of the Risch algorithm that have not yet been worked on, including all three cases of exponential, logarithmic, and trigonometric functions. Make sure the core algorithms fit together correctly with this new functionality. Work on determining substitutions for the integration of sines and cosines, ensuring that transformations do not result in any singularities.

***Weeks 7-8 (July 11 - July 17)***

Complete any remaining work necessary for the implementation of the Risch algorithm in the case of transcendental functions. For example, implement the algorithm in the paper "Simplification of real elementary functions" (by Bronstein), viewable at http://dl.acm.org/citation.cfm?id=74566. This will allow for connecting previous algorithms to the integrator. 

***Weeks 9-10 (July 25 - July 31)***
Begin work on the Risch algorithm for algebraic functions. Begin writing documentation for this challenge, particularly in case the work is not completed, so that results can be improved upon later and maintained more easily.

***Weeks 11-12 (August 8 - August 14)***
Work on extending the Risch algorithm to non-elementary functions, if possible. Otherwise, this will be a buffer period.

***Weeks 13 (August 15 - August 23)***
This is the final week of the program, so I will be done with implementation of functionality. Review code to look for bugs, complete documentation for the Risch algorithm's usage in SciPy, and expand the existing test suite.

Additional Information
----------------------
I have a blog from the last two summers (http://muellergsoc.blogspot.com/), which I intend to use again weekly this summer for progress reports. I will also be available for regular contact with my project mentors over the course of the summer through Gitter (handle @amras1), email, phone calls, or any other mutually convenient form of communication.