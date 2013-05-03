**Name**: Angus Griffith

**Enrolment**: 4th year Mathematics at the Australian National University.

## Contact details:
**Email**: 16sn6uv@gmail.com

**IRC Nick**: sn6uv

**Github**: sn6uv

Email is probably the best way to contact me since I'm not always on IRC. Living in Australia, I'll also probably be sleeping when the rest of the world awake.

## Short Bio / Background overview
The majority of my university courses are in mathematics with focuses on real/complex analysis and computational maths, I've also done some courses and research projects in theoretical physics and computational chemistry. I'm currently the main developer and maintainer of [Mathics](http://mathics.org) (an open source Mathematica clone written in Python),

## Me the Person
* I've been using Linux as my primary desktop OS for 5 years now. Arch Linux is my distro of choice. 
* Editor: vim, because I find it much faster to code with and it's preinstalled on most of the platforms I use. In particular I like the syntax highlighting, and macros. [my vimrc](https://github.com/sn6uv/my-configs/blob/master/.vimrc).
* My programming knowledge is mostly self-taught after and I'm familiar with C/C++, Javascript, Fortran90/95, Mathematica, but Python is by far my favourite language. One project I'm proud of is the Plotting in Mathics [live demo](http://mathics.net/#queries=Plot3D%5Bx%20%5E2%20y%20%2F%20%28y%5E2%20%2B%201%29%2C%20%7Bx%2C%20-3%2C%203%7D%2C%20%7By%2C%20-3%2C%203%7D%5D&queries=ParametricPlot%5B%7BCos%5Bu%5D%20%2F%20u%2C%20Sin%5Bu%5D%20%2F%20u%7D%2C%20%7Bu%2C%200%2C%2050%7D%2C%20PlotRange-%3E0.5%5D). In particular the adaptive sampling algorithm and the interactive 3D plot.
* I've contributed almost 30K lines of (mostly Python) code (see [here](https://github.com/poeschko/Mathics/contributors)) to Mathics including the Mathics parser, PyPy compatibility, and various other improvements.
* One feature of Python I really like is list comprehension.
* Cool example: Sympy's integrate function allows Mathics to perform an integral Mathematica can't [live demo](http://mathics.net/#queries=Integrate%5B1%20%2F%20%281%20-%204%20x%20%2B%20x%20%5E%202%29%2C%20x%5D). 
* I've used svn, cvs and git. I prefer git over the others. 

## Me and the Project
* I hope to drastically improve Sympy's parsing module. In particular I want to implement fast (LALR(1)??) parsers for Sympy, Mathematica along with some subset (up for debate) of C, Latex, Fortran, Matlab and Python, MathML. 
* Allowing Sympy to parse the Mathematica Language ([Wolfram are yet to come up with a good name for it](http://blog.stephenwolfram.com/2013/02/what-should-we-call-the-language-of-mathematica/)) in particular would be very useful for projects such as Sympy Gamma.
* I recently wrote a LALR(1) Mathematica parser for Mathics [(available here)](https://github.com/poeschko/Mathics/blob/master/mathics/core/parser.py) using python lex/yacc (ply) because the previous Earley parser (using spark) was too slow. This parser will be deployed with the next version of Mathics. I've contributed to the `TeXForm` function in Mathics (converts Mathics expressions to LaTeX code). In particular I wrote the code that converts arbitrary 3D graphics to LaTeX.
* I'll be moving house in mid July which may impact my progress for that week only. I will be returning to university part time from the 27th of July. Through prior experience (working 20+ hrs/week on Mathics while studying full time) I am confident that I will be able to maintain the 40 hours a week required of me throughout the entire project's duration.
* Rough Timeline:
  * Week 1 : Refactor the parser framework so that it is more usable (plan the API in conjunction with the Sympy|Gamma developers and other stakeholders). 
  * Weeks 2-4 : Adapt Mathics' Mathematica parser for Sympy. This will involve compiling a list of conversions (again some Mathics code can probably be recycled). For example `LaguerreL[n, a, x]` becomes `laguerre_poly(n, x, a)`. This will take longer depending on how much of the Mathematica language we intend to support. Some language forms, in particular Mathematica's patterns [here's an introduction](http://reference.wolfram.com/mathematica/tutorial/Introduction-Patterns.html) will be potentially difficult to convert to Sympy. I can also adapt many of the Mathics tests when writing tests for the Mathematica parser.
  * Weeks 5-12 : Write other parsers. I know this is exceptionally vague, but the process will be largely dependent on which language we choose and whether it's possible to reuse someone else's parser. If I'm writing a parser from scratch I'll probably use `ply` since it's fast and it's what I'm most familiar with. My preference would be to write a MathML parser since that will probably be of most use for the web applications using sympy (SympyLive and Sympy | Gamma). Once we decide what parsers would be most beneficial I will plan a much more rigorous timeline for this section). 