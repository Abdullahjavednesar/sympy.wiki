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
I am currently pursuing a Bachelor's Degree in Computer Science and a possible minor in Applied Mathematics. I have the most experience coding in Python, as I took Introduction to Computing for Engineers and Applied Scientists (Python) in the fall semester of my freshmen year. I also have some experience in Java, HTML, CSS, and Matlab from classes and projects that I have worked on in the past. I've also taken Multivariable Calculus so I have a good understanding of how different coordinate systems work. My favorite text editor is vi. Although it took a period of time to get used to only using the keyboard, I've found that it was much faster and more efficient for me to use than other text editors since I can just stay in the terminal. 

My favorite project that I've worked on so far is when I coded the game 2048 in java for a final project in my senior year. I liked creating the GUI and while the algorithm seemed simple in the beginning, I realized some tricky obstacles while coding, which made the finished project extremely rewarding. The most advanced Python feature I've used is NumPy. I used NumPy last semester for my Percolation program, as well as the Nearest Neighbor problem. Unfortunately, I haven't had any experience with git or version control, but I'm extremely excited to learn more about it.

Favorite feature of SymPy:

#THE PROJECT

The goal of the project is to create a system for the Vector class so it can take in coordinate systems other than Cartesian Coordinates. This project is exciting to me because I am very familiar with the material as I've taken multivariable calculus before and while I've never written code for class systems before, I am really excited to learn how to write it based on concepts that are familiar to me. I've also taken classes such as Mathematical Modeling and Differential Equations as math has always been a favorite subject of mine, so combining both math and computer science is extremely interesting. My idea for the class structure is first split it into 2D and 3D coordinates. For 2D, there are Cartesian coordinates (x,y) and Polar coordinates (r,theta). Then, in the 3D subclass, there are Spherical coordinates (rho, phi, theta), Cylindrical coordinates (r, theta, z), and Cartesian coordinates (x,y,z). 
These are the main systems that I would look at. If there was extra time, I would look into more advanced coordinate systems just as log-polar coordinates, Plucker coordinates, etc. 

#TIMELINE

Weeks 1-2: constructing basic structure of the Vector class for multiple coordinate systems; setting up variables, relating variables from one system to another so user can change coordinate systems easily

Weeks 3-5: Be able to calculate derivatives, Jacobians, surface area, volume, divergence, curl, etc

Weeks 6-8: Work on being able to implement Green’s Theorem, Stoke’s Theorem, Divergence Theorem. Look into transformations into any uvw-plane

Weeks 9-10: Look into plotting module, right now plotting module only has Cartesian coordinates as well

Weeks 11-etc


#PATCH

Unmerged: (https://github.com/wanlinxie/sympy/pull/1)
This is my first pull request. I went on the SymPy issues list and saw this problem: (https://code.google.com/p/sympy/issues/detail?id=3223&q=label%3AEasyToFix&colspec=ID+Type+Status+Priority+Milestone+Reporter+Summary+Stars&)
I used recursion to make the algorithm more efficient. The reason it took so long is because it expanded the polynomial, so if there was a large exponent, the algorithm could be extremely slow. 
