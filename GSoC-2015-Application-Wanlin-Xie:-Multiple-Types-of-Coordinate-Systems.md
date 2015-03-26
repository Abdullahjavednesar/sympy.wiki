#TITLE
##SymPy - Implementing Multiple Types of Coordinate Systems

#ABOUT ME

**Name:** Wanlin Xie

**University:** Columbia University, freshman

**Timezone:** Eastern Standard Time

**Contact Info:**

* Email: wx2161@columbia.edu
* Github User: wanlinxie

**Bio/Background:**
I am currently pursuing a Bachelor's Degree in Computer Science and a possible minor in Applied Mathematics. I have the most experience coding in Python, as I took Introduction to Computing for Engineers and Applied Scientists (Python) in the fall semester of my freshmen year. I also have some experience in Java, HTML, CSS, and Matlab from classes and projects that I have worked on in the past. I've also taken Multivariable Calculus so I have a good understanding of how different coordinate systems work. My favorite text editor is vi. Although it took a period of time to get used to only using the keyboard, I've found that it was much faster and more efficient for me to use than other text editors since I can just stay in the terminal. My favorite part of Python that is different from Java and Matlab is it is much more mathematical and simple in that way. I like math because it is extremely formulaic and it is easy to understand once you understand the concept. Similarly, Python is so much simpler in its syntax and code (don’t have to worry about semicolons) and the way it defines its functions and variables are much more straightforward and easy for me to follow.

My favorite project that I've worked on so far is when I coded the game 2048 in java for a final project in my senior year. It was an extremely popular game at the time and everyone was playing it so I thought it would be interesting to make it myself since I was familiar with how it worked. I created the GUI and while the algorithm seemed simple in the beginning, I realized some tricky obstacles while coding, which made the finished project extremely rewarding. I worked with recursion, exception handling, KeyListeners, etc. which really helped me develop my coding skills. I like learning while I code as that has always been the fastest way I’ve learned. The most advanced Python feature I've used is NumPy. I used NumPy last semester for my Percolation program, as well as the Nearest Neighbor problem. Unfortunately, I haven't had any experience with git or version control, but I'm extremely excited to learn more about it. 

**Favorite feature of SymPy:**
Although I have not had that much experience with SymPy, the thing I’ve encountered that I find the most interesting is dsolve. Below is some code that shows dsolve at work:

    >>> d = Eq(f(x).diff(x),x**2-3*x)
    >>> dsolve(d,f(x))

Although it seems simple, I think that it has so many interesting possibilities. For example I tried to solve f(x,y) using partial derivatives:

    >>> d=Eq(f(x,y).diff(x),3+2*x*y)
    >>> e=Eq(f(x,y).diff(y),x**2-3*y**2)
    >>> dsolve(f(x,y))
    >>> dsolve(d,e,f(x,y))

Both led to errors. However, I think that it is very possible to make this work in the future. Because I have taken a lot of calculus, I find this so great because of how fast SymPy is. Even when integrating high exponents, it is much speedier than other platforms I’ve used.

    >>> integrate(sin(x)**10,x)
    63*x/256 - sin(x)**9*cos(x)/10 - 9*sin(x)**7*cos(x)/80 - 21*sin(x)**5*cos(x)/160 - 21*sin(x)**3*cos(x)/128 - 63*sin(x)*cos(x)/256

Even this computation took less than a second which I found extremely impressive. I really hope I get the opportunity to contribute to these algorithms and be a part of this wonderful project.


#THE PROJECT

The goal of the project is to create a system for the Vector class so it can take in coordinate systems other than Cartesian Coordinates. This project is exciting to me because I am very familiar with the material as I've taken multivariable calculus before and while I've never written code for class systems before, I am really excited to learn how to write it based on concepts that are familiar to me. I've also taken classes such as Mathematical Modeling and Differential Equations as math has always been a favorite subject of mine, so combining both math and computer science is extremely interesting. My idea for the class structure is first split it into 2D and 3D coordinates. For 2D, there are Cartesian coordinates (x,y) and Polar coordinates (r,theta). Then, in the 3D subclass, there are Spherical coordinates (rho, phi, theta), Cylindrical coordinates (r, theta, z), and Cartesian coordinates (x,y,z). 
These are the main systems that I would look at. If there was extra time, I would look into more advanced coordinate systems just as log-polar coordinates, Plucker coordinates, etc. 

#TIMELINE

Weeks 1-2: constructing basic structure of the Vector class for multiple coordinate systems; setting up variables, relating variables from one system to another so user can change coordinate systems easily

Weeks 3-5: Be able to calculate derivatives, Jacobians, surface area, volume, divergence, curl, etc

Weeks 6-8: Work on being able to implement Green’s Theorem, Stoke’s Theorem, Divergence Theorem. Look into transformations into any uvw-plane

Weeks 9-10: Look into plotting module, right now plotting module only has Cartesian coordinates as well

Weeks 11-etc: Go over everything, run lots of test cases, 3D plotting, etc.


#PATCH

Unmerged: (https://github.com/wanlinxie/sympy/pull/1)
This is my first pull request. I went on the SymPy issues list and saw this problem: (https://code.google.com/p/sympy/issues/detail?id=3223&q=label%3AEasyToFix&colspec=ID+Type+Status+Priority+Milestone+Reporter+Summary+Stars&)
I used recursion to make the algorithm more efficient. The reason it took so long is because it expanded the polynomial, so if there was a large exponent, the algorithm could be extremely slow. 