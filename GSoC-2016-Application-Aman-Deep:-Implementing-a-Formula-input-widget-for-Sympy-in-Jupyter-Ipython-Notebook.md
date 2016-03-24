# Implementing a Formula input widget for Sympy in Jupyter/Ipython Notebook

## Personal Details

**Name:** Aman Deep  
**College:** National Institute of Technology, Durgapur  
**Email :** amandeep1024@gmail.com  
**Github username:** [hiamandeep](https://github.com/hiamandeep)  
**Blog:** www.techinfected.net  

**My Google Groups Idea Discussion Thread:** https://groups.google.com/forum/#!topic/sympy/28cWReuChdI  

##Short Biography

I am from India, Currently in Second year BTech, studying Information Technology at National Institute of Technology, Durgapur. I have done 5 tasks in Google Code-In 2011. I love working on Ideas. I also write blog on Linux/FOSS (www.techinfected.net).  

Apart from coding, I love music, Especially Classic Rock. I also play Guitar.

##Platform & Editor Experience  

I use Ubuntu 15.10 as my primary operating system, I also use windows.  

I use SublimeText 3 for large projects and vim for small programs.  
I have intermediate expertise in vim.  

##Programming Experience

I know C and Python Programming Language.  

In web,  
I know Javascript, JQuery, Html, Css, Bootstrap, Django, Mysql.  

I have built a website for my club using Django and Bootstrap along with a senior. Live at www.onlinetreasurehunt.herokuapp.com hosted on heroku.  

Github repo: https://github.com/hiamandeep/online_treasure_hunt_sammita

I have also customized [my blog](www.techinfected.net)’s  template to a great extent.  

I have been using Git and Github for some time. I am acquainted with them.  



##My Experience with Python  
 
I liked the python language ever since I first used it. I love it for the readability that it provides. I like how the code is written in less number of lines.  

### My Projects in Python  

1. A Basic Gui Calculator in Python Using Tkinter. [Github link](https://github.com/hiamandeep/tkcalc)  

 I have also written a blog post describing, usage and how I wrote the code [Link](http://www.techinfected.net/2016/02/make-gui-calculator-in-python-windows-linux.html)

2. A Basic Music Player written in Python Using Gstreamer. [Github Repo](https://github.com/hiamandeep/pieplayer)  

3. A keylogger for linux written in Python using pyxhook module. [Github Repo](https://github.com/hiamandeep/py-keylogger)  

 I have also written an article on my blog showing usage and explaining code [Link](http://www.techinfected.net/2015/10/how-to-make-simple-basic-keylogger-in-python-for-linux.html)  

##The Project
Jupyter is a web-application used to create live-code with explanation text, Image, Plots, equations. It is widely used in teaching purposes, scientific community and other areas.  
  
In order to do a symbolic computation using sympy, A user has to enter the equation/formula in sympy   form/expression. If a Formula input widget is created then It will be very easy for the user to enter formula and also edit it.  

Having such a feature will make using Sympy much more easier and will be very useful to the end-users, making things much simpler for them.   

I will be using MathQuill for entering the Mathematical expression and then converting MathQuill expression into an equivalent Sympy expression.  
  
**Aim:** To create a formula editing widget in Jupyter/Ipython Notebook

The Project can be divided into 2 major parts:

* Implementing a MathQuill widget in Jupyter Notebook .
* Conversion of mathquill expression to python.

###Part 1:  

I have used MathQuill for entering and editing the formula, which will then be converted into corresponding Sympy Expression.  

MathQuill is a WYSIWYG Latex Math Editor. It uses Mozilla Public License.  

The arrow keys or mouse  are used to move the cursor in the input box.   
For entering Math Symbols, MathQuill takes input in latex. For example: to enter an integration sign in mathquill, the we need to type `\int`  

I have already made a prototype MathQuill Widget in Jupyter. It is working fine.  

Here is a screenshot:  
  
  ![widget_prototype](https://3.bp.blogspot.com/-YM5_wqtV17I/VvMybG2HPJI/AAAAAAAABiU/dA6d77hbvBw9IeSmnJ2tK9APlExBZz-vA/s1600/final.png)  

  
Here is the link to the code: http://nbviewer.jupyter.org/gist/hiamandeep/bdbf23e83a554d643371   
Note: to run the notebook, you will need to download my file from the link and run it locally (First, install Jupyter ) or run it on https://try.jupyter.org/   


I have added buttons to the widget for symbols so that the user doesn’t have to know the latex commands. 
When the user clicks on the button, the sign is inserted into the current cursor position and user can move around the area to fill values in different cells, for example: upper & lower limits in definite integral.  


##How I Implemented the Prototype Widget:  

First, I hard coded the Html and the Javascript part of the MathQuill Api code as python string in the Jupyter Notebook Cell. After running that cell using Ipython’s HTML function. I was able to produce MathQuill MathField box inside the Notebook.  

Here is the code: http://nbviewer.jupyter.org/gist/hiamandeep/52ccdce87c40fb021048  


But this was just a page being rendered in Jupyter, I had to make a widget out of it.  

So, I went through Ipython’s Documentation and some online resources and to see how an Ipython widget is made.  

An Ipython Widget consists of a Back-end Widget and a Front-end Widget.  
The Back-end part is written in python and the front-end in Javascript using Backbone.js, It is an MVC (Model view controller) framework written in Javascript.   

Simply passing the string containing the Html & javascript from backend to frontend where it is rendered using JQuery’s html function.  

Finally, calling the widget shows the MathQuill Input area inside the Jupyter Notebook.  

    mathquill=(MyWidget())  
    mathquill      

Here is my code: http://nbviewer.jupyter.org/gist/hiamandeep/e337ca54e6ccf041fe81  

Then, I further Improved the MathQuill Html and Javascript code, and added buttons to the widget to make it user friendly.  

And finally this is my prototype widget code: http://nbviewer.jupyter.org/gist/hiamandeep/bdbf23e83a554d643371  

**Further Plans:**  

Every possible Symbol button will be added. The buttons will be categorized in sections. For example: Numbers, Basic Math, Trigonometry, Calculus and so on. There will be a dropdown menu for accessing the category, hence making it uncluttered. And, the commonly used buttons will also be placed outside.   
And of course, the user experience will be improved by designing the interface well.  

So, after I design the complete interface, It will be just a matter of replacing my existing html & javascript code with the new complete code.  

###Part 2:

MathQuill to Sympy expression

**Different Approaches:**

####Approach 1:

Get Sympy expression using the  latex generated by MathQuill latex method and convert it using the latex2sympy package.  

latex2sympy is a software package which accepts a latex input and produces its equivalent sympy expression. 

So, I will get latex expression from MathQuill and after entering that expression I get sympy expression. 

Sympy2latex works well to a good extent. Though, there are some issues that needs to be fixed.  

In fact, I submitted an issue regarding the formatting of exponent and integration and they were fixed, [PR #6](https://github.com/augustt198/latex2sympy/issues/6) and [PR #8](https://github.com/augustt198/latex2sympy/issues/8). I also fixed one minor issue [PR #9](https://github.com/augustt198/latex2sympy/pull/9) (Merged)  
 
Another Issue that I fixed myself was that, MathQuill produces `\left` and `\right` , if there is brackets in equation, they are actually latex commands to make sure that the brackets are of the same height of the  expression in html rendered form. 

But this is unnecessary and only creates problem in conversion, so I edited the mathquill.js file and  removed the ‘\left’ and ‘\right’ from the return statement in latex method. So, the problem is solved.  
Here is the modified mathquill.js: [Link](https://gist.githubusercontent.com/hiamandeep/c8a5b2d2586691dee62e/raw/a27cf5888024f1c8aff1dcac62c39c534e44340c/mathquill_custom.js)  

Here is an example to show, what I mean.  

For an expression: 1/(a+b)  
 
MathQuill’s latex:  `\frac{1}{\left(a+b\right)} ` 

Modified MathQuill’s latex: `\frac{1}{a+b}`  


Some examples showing conversions from mathquill latex to sympy.


    >>> from process_latex import process_sympy
    >>>
    >>> process_sympy(r"\frac{d}{dx}x^4")
    Derivative(x**4, x)
    >>>
    >>> process_sympy(r"\int x^2dx")
    Integral(x**2, x)
    >>>
    >>> process_sympy(r"\int2^{(x+3)}dx")
    Integral(2**(x + 3), x)
    >>>
    >>> process_sympy(r"\int_0^{\infty}\sin xdx")
    Integral(sin(x), (x, 0, oo))
    >>>
    >>> process_sympy(r" \lim_{x\to4}\frac{2-\sqrt{x}}{4-x}")
    Limit((-sqrt(x) + 2)/(-x + 4), x, 4)

Problems with this approach:  

The author of this package has not updated his status on whether he would like to move it into sympy PR #1 
I have asked the author about any updates on this.  

But of course the package can be used without merging it into sympy. So, I will have to learn very well, how the latex2sympy source code is written.  

There is no documentation about the source code available as of now.  
Since This package depends on Antlr4, I will have to learn that.  

Advantage with this approach:  

I have tried this parser with many different expressions and it works well. Though, I also found some issues.  
I won’t have to start from scratch.  

####Approach 2:  

To find out the data structure that MathQuill uses to store the javascript expression tree and then traversing the expression tree in python with some traversal algorithm should convert the expression into a python expression.

**Advantage of this approach:**
This approach is much more desirable, since we won’t have to depend on any other software package (like latex2sympy) and also any parser (like antlr4) is not required here. 


####Approach 3:  

Conversion of the latex to Content MathML using SnuggleTex, and then converting Content MathML to Sympy expression.  

But, SnuggleTex has only few content mathml features. 

And I also couldn’t find anything other than SnuggleTex for conversion to Content MathML

So, there is very less chance that I will go with this approach.  

##How Do I fit in  

Working on Gui for sympy was my idea and with the help of my mentors, I was shown where and exactly what I should be working on, and I really liked it. I love working on user interfaces. It really excites me that lots of people will be using what I with the help of the opensource community will create. By implementing the widget, I will be making things lot simpler for many people. I have already made some prototype. I know exactly what to do. I may face problems sometimes but I alway try and try and ultimately I fix the problem.   


Work that I have done so far.   
  
1. Made an Interactive Plot in Jupyter Notebook. (Not much related to current idea)  

2. Made A basic Prototype MathQuill Widget in Jupyter Notebook.  

In the Process I learnt some basics of Backbone.js (an MVC in Javascript) which is used to make widgets in   Jupyter/Ipython Notebook. And also some Parsing basics with Antlr4.
  


##Patches Submitted in Sympy 
  
* (Open) [PR #10869](https://github.com/sympy/sympy/pull/10869) Added an example of an interactive plot using matplotlib in Jupyter Notebook.   
* (Open) [PR #10871](https://github.com/sympy/sympy/pull/10871) Made code simpler and fixed compatibility issue with python3  
* (Open) [PR #10872](https://github.com/sympy/sympy/pull/10872) Fixed python2 Compatibility  
* (Merged) [PR #10797](https://github.com/sympy/sympy/pull/10797) Placed import statement at top to maintain consistency and readability.  
* (Merged) [PR #10838](https://github.com/sympy/sympy/pull/10838) Fixed two typos in enumerative.py   
* (Open) [PR #10819](https://github.com/sympy/sympy/pull/10819) Fixed missing codes readme.rst  
* (Open) [PR #10765](https://github.com/sympy/sympy/pull/10765) Updated readme.rst  

##Patches Submitted in latex2sympy:

(Merged) [PR #9](https://github.com/augustt198/latex2sympy/pull/9) corrected the latex expressions for exponents 

##Bugs/Issues raised  
* (Closed) [PR #6](https://github.com/augustt198/latex2sympy/issues/6) Exponent Problem.  
* (Open) [PR #7](https://github.com/augustt198/latex2sympy/issues/7) Fix undefined symbols problems.  
* (Closed) [PR #8](https://github.com/augustt198/latex2sympy/issues/8) Improve Integration  


##Commitment  

I will be giving 50 hours or more, a week for my GSoC project.  
I won’t be taking vacations. I will devote all my time to the project.  
Even after the Summer of code ends, I will still work on my project. Since it will be just the beginning of the new semester so there won’t be much to study.  


## Schedule  
Community Bonding Period (22nd April to 22nd May ):  
My exams ends on 6th May. So, I can start working from 7th May.  

**Week 1,2**

Read SymPy Documentation and make myself familiar with all libraries and modules.  
Go through Sympy Github Repo and make myself familiar with its code base.  
Interact with Jupyter/Ipython community and get information about implementation of my prototype widget.  

1st half of the coding period ( 23rd May - 28th June ) :  

**Week 3:**

First of all, I will be working on the conversion of Mathquill expression to sympy, Since It is the most important and challenging part of the project.

I will have to decide which approach to take for conversion of Mathquill to sympy form.
Since Approach 2 is much desired, I will do extensive study of the MathQuill.js to see if I can get some tree expression. And based on the progress, I will finally decide whether I should go with Approach 1 or Approach 2.

**Week 4**

If I go with Approach 1:

* In the latex2sympy package, I will study the grammar file PS.g4 (Written in Antlr4) and understand how the lexing is done i.e.  how the expression is broken down into sub-expression and matched with the lexer rules and when the lexing is complete how the parsing is done.

* Study the process_latex.py file, which tells antlr to lex the latex expression, parse it and walk it and attach listener to it.  (the listener listens for a parser rule which gets triggered). 

**Week 5, 6**  

* Start working on the issues with latex2symy.
* Try all kinds of complex math expressions to see if it works with all.

 
**( 28th June to 16 August ):**

**Week 7,8**

Integrate MathQuill Prototype Widget and latex2sympy.   
Improve User Interface of the Widget.  

I will be writing blog describing the progress that I make with the project. In fact I love writing blog. I own one  already (www.techinfected.net)  and I have written 37 posts on technical topics.  

##References  

* [MathQuill Documentation](https://github.com/mathquill/mathquill#readmehttp://mathquill.com)  
* [Jupyter Notebook Documentation](https://jupyter.readthedocs.org/en/latest/)   
* [Examples on Custom Ipython Widget](https://github.com/ipython/ipython-in-depth/blob/master/examples/Interactive%20Widgets/Custom%20Widget%20-%20Hello%20World.ipynb)   
* [latex2sympy github repo](https://github.com/augustt198/latex2sympy)  
* [Discussion on latex2sympy integration with sympy](https://github.com/augustt198/latex2sympy/issues/1)  
* [Antlr4 reference](https://pragprog.com/book/tpantlr2/the-definitive-antlr-4-reference) 
* [ANTLR 4: using the lexer, parser and listener with example grammar](http://www.theendian.com/blog/antlr-4-lexer-parser-and-listener-with-example-grammar/) 



 












