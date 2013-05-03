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
* I'd like to do a total rewrite of the `assumptions` module and introduce a global

## Project Ideas
### Idea1
Maintain a 'global' assumptions list (similar to `global_assumptions`, but perhaps renamed to just `assumptions`) which onto which assumptions can pushed/popped using the `with assuming` construct:
```
>>> from sympy import assumptions, assuming, Symbol
>>> x, y = Symbol('x'), Symbol('y')
>>> # assumptions behaves just like global_assumptions
>>> print assumptions
AssumptionsContext([])
>>> assumptions.add(y < 0)
>>> print assumptions
AssumptionsContext([y < 0])
>>> with assuming(x > 0):    # modifies the assumptions
       print assumptions
AssumptionsContext([x > 0, y < 0])
>>> print assumptions
AssumptionsContext([y < 0])
```
Important things to consider:
* `assuming` something already in `assumptions`, in particular not removing it when `assuming.__exit__` is called.
* How assumptions can be used effectively by other sympy functions e.g. Refine, Integrate, etc. 