Email- angadh.n@gmail.com; asnanjangud@ucdavis.edu

Github- angadhn

**About Me**
***
 I’m Angadh Nanjangud, a third year PhD student in the Mechanical and Aerospace Engineering Department at the University of California, Davis. The focus of my research is on the dynamics of variable mass systems. Over the course of my stay at UC Davis, I have taken courses on advanced and multi-body dynamics, mechanical design, advanced control systems and linear systems.

**Coding platform**
***
 I currently work on Windows and am acclimating myself to Linux and version control (Git and Github) in preparation for the Summer of Code. I am proficient programming in Matlab and LabView. I’ve begun learning Python, SymPy (in particular, sympy.physics.mechanics) over the last three months. I also have some rudimentary experience programming with C and Mathematica.

**Overview**
***

sympy.physics.mechanics was developed as part of two previous GSoC projects by Luke Peterson and Gilbert Gede. It is a package geared towards the derivation of equations of motion for mechanical systems, from simple particle motion to complex multi-body systems. To explain how it works in a brief manner, the package requires the user to define the parameters of the system such as the geometry, the mass and inertia associated with different components of the system and the forces and torques acting on this system. Its algorithms determine both the kinematic relationships of the system configuration, i.e. the velocities and accelerations and the kinetics, forces and torques, acting on the system. These quantities and relationships can then be used to derive the equations of motion with various methods, with a Kane’s method implemented as generic automated method. All of this information can finally be used to obtain equations of motion which can be solved to glean information on the trajectory of the motion of a system and/or its different components.

I have been using sympy.physics.mechanics for about 3 months now to study various dynamical systems. I’ve found it to be an extremely powerful tool but there is considerable scope for improvement. To this effect I have made a list of goals.

**Goals**
***

**Code optimization**- As has been documented in [1], two operations are extremely time consuming for complex systems: substitution and differentiation. For example, we’ve found that the solution to the bicycle example takes about 30 minutes to compute. Thus, the idea here is to investigate the .subs() and .diff() commands and make requisite changes to speed them up. The contribution of this would not benefit just users of the mechanics submodule but users of sympy in general. I will spend time learning how these algorithms are implemented, research alternatives and improvements, and finally implement the faster versions in the SymPy codebase.

**Helper functions**- Autolev (now defunct) was a commercial software package which derives equations of motion of mechanical systems symbolically and in many ways was the inspiration for sympy.physics.mechanics. It had a plethora of helper functions outside of the core and it is my goal to add as many of those helper functions to the sympy.physics.mechanics. I have already identified a few of the helper functions that I would like to add to the sympy.physics.mechanics package which I think would be extremely beneficial:

1. the momentum helper function which will determine the linear, angular, and even possibly the generalized momenta as defined in [2] or any text on classical dynamics

2. the kinetic energy and potential energy helper function that will determine the kinetic and potential energies of the system as a function of time

3. helper functions to determine partial velocities with respect to generalized speeds.

4.  gravity helper function to attach gravitational forces to particles and bodies.

I will continue to peruse the literature and add several more helper functions. The helper functions mentioned above will prove to be significant for my work in the next goal.

**Methods**- In theory, sympy.physics.mechanics has the necessary tools to derive the equations of motion by any method (Newton-Euler, Gibbs-Appel, Lagrange, etc), but the only method which has been implemented in a generic fashion is Kane’s method. For example, if one sets up a simple pendulum in sympy, one only has to simply execute a command, kane(simple pendulum) to obtain it’s equation of motion. Kane’s method was chosen as the first implementation because it lends itself well to design as a computer algorithm.
 
Unfortunately, not everyone has an understanding of how Kane’s method works, as it is a fairly recent development in the field of dynamics of mechanical systems. So, I feel it is in the best interest to add at least one new method of equation of motion derivation to sympy.physics.mechanics. The Newton-Euler method is the most common and well known method, probably with Lagrange’s falling in second. If the Newton-Euler method was implemented, the software may be appealing to many more people, especially all basic physics and engineering students, from high school through college. Apart from Kane’s methods, I would like to add at least another method to the sympy.physics.mechanics- either Newton-Euler and/or Lagrange techniques. Ideally, the intention is to implement the Newton-Euler technique and follow it up with Lagrange’s technique.

I have already mentioned in goal 2 that helper functions will be significant to my work in goal 3 and I would like to explain that here; Newton’s second law state[3] that the net force acting on a particle is equal to the time rate of change of it’s linear momentum. Similarly Euler has a second law of motion which states that [4] the net external moments acting on a body is equal to the time rate of change of angular momentum about a point. Thus, to implement the Newton-Euler technique, one needs to be armed with the different momenta of both particles and rigid bodies which will be readily available in the helper functions. It should then be a relatively straightforward task to then be able to write code so that the user would only have to type in the name of the method to obtain the equation of motion, say newton_euler(simplependulum).

Similarly. Lagrange’s technique[5] hinges upon the knowledge of kinetic energy and potential energy of the system to determine the Lagrangian which is defined as the sum of the kinetic and potential energies. To finally obtain the equations of motion one also needs the partial velocities. All of these will be available with the helper functions that I have already spoken about. The implementation of this technique would be less straightforward though; determination of lagrange multipliers[6] proves to be necessary when the system has motion constraints a.k.a nonholonomic constraints. A lot more thought would have to be applied to implement this method and hence it’s not on the top of my priority list. I will work on it if I finish up subsequent tasks and have left over time.

**Code output**- Currently, the equations of motion generated in mechanics are generally only able to be solved numerically. This transition from the symbolic framework provided by SymPy to a numerical one requires dependencies such as SciPy. Matlab, Octave, etc. I’d like to create a code output model for supporting generic code output to any language. This would leverage SymPy’s generic code output functionality, potentially improve it and create a custom class structure for integration output code. The model would have a plugin architecture so that output types could easily be added and I will implement code output for the most popular languages. The code output will properly account for system inputs and outputs with specified quantities being treated separately. The following is example code showing possible functionality for outputting code from a Kane object for a single degree of freedom system:

````
co = code_output(kane, "outfile")

co.get_parameters()

## output should be [lB, mA, g, lA, mB]

co.give_parameters([1.72, 20, 9.81, 3, 60])

co.get_initialconditions()

## output should be [q1, u1]

co.give_initialconditions([.1, .106])

co.give_time_int([0,10,1000])



co.write_settings_file()

co.write_rhs_file('SciPy')

import outfile

outfile.main()
````

This basically involves writing all the parameters and initial conditions of our system to another file, which in this case is called ‘outfile’, and simulating it in SciPy. It is not completely intuitive and at the same time, has its limitations, it’s currently not possible to directly specify input parameters that are functions of time.

Thus, increasing the code output for multiple platforms such as C, Fortran, MATLAB, SciLab, GNU Scientific library, OCTAVE, etc. seems to be an obvious goal for this project. Being able to easily import the equations to the desired platform would make this package more appealing towards students, academicians and technicians so that people can then analyse these systems on the platforms they are most at ease with thus eliminating frustration associated with familiarizing themselves with another program.

**Documentation**- Apart from maintaining a weekly blog post and working on the documentation for the tasks defined above, I will work on existing documentation for sympy.physics.mechanics to make it more accessible to the novice user. The current documentation on sympy.physics.mechanics assumes basic knowledge of undergraduate dynamics or that a user is in a class where he/she is learning dynamics along with sympy.physics.mechanics. The goal here is thus to create sufficient documentation that the user can learn to use the package without any prior introduction to the material. This would involve the following-

*  documentation explaining the basic aspects of dynamics. This would involve explaining how one does kinematics (velocities and accelerations) and merge this with learning how to do the same things on sympy.physics.mechanics. This would then progress to discussing mass/inertia properties of systems followed up with a discussion of forces and then once again instructing the user how to tie all this up with sympy.physics.mechanics.

* more worked examples to train the user to completely derive equations of motion for systems. This would be in done in a manner where the complexity of systems increases as the user gains more experience and intuition.

* writing workbooks so that the users can learn to implement the knowledge that they gained on the package.

* documentation on the new methods

I also envision incorporating the ipython notebooks feature so that the users can concentrate on learning the package and bypass having to deal with setup of Python on their computers. Ipython notebooks will facilitate the understanding of the intricacies of each line of code that is written by the user.

**Timeline**
***

My timeline is as follows-

* **pre-GSoC Familiarization period**- I will be working on getting to know the sympy community better, survey the documentation and further my knowledge on Python and SymPy and also begin working on goal 1 described above. This is because I will be unable to devote 40 hours in the first couple of weeks as defined by the GSoC calendar as it corresponds to the last few days of school here (which are the busiest of the quarter). So, I will distribute those hours in this period and over the summer as I have no other breaks planned then. I will also begin to plan out the documentation structure more rigorously.

* **Weeks 1, 2 and 3**- I will work on improving the .subs() and .diff() commands and iron out the kinks. Pull request will be submitted upon completion of work on each of the commands. I foresee the first pull request coming in the middle of the second week and  another at the end of the third week. In this period I will also dedicate some time to work on the documentation and update my weekly blog post..

* **Weeks 4 and 5**- Write code for the helper functions. I will submit pull requests at completion of each of the helper functions. I foresee submitting pull requests approximately every 3-4 days in this stage. I will also continue to work on documentation at this stage and update my weekly blog post.

* **Weeks 6 and 7**- I will work on the Newton Euler technique and possibly the Lagrange technique in this phase. Pull request will be submitted once I have each of the techniques implemented. Continue work on documentation at this stage and update weekly blog post.

* **Weeks 8 and 10**- Identify the most commonly used platforms for analysis, research how to generate outputs for these multiple platforms in order of popularity. Pull request will be submitted at completion of code output for each platform. Continue to work on documentation at this stage and update blog post.

* **Weeks 10 and 12**- Finish up documentation and update my blog post. Polish up all my code, which will probably be needed. 

As already mentioned above, I may be unable to commit 40 hours in the opening couple of weeks (May 23-June 5) after which I will be committing a full 40 hours/week at the least. As I have no other breaks planned for the summer I’m sure I can squeeze in the hours that I miss in the first week or two. I will strictly adhere to this timeline to the best of my ability.

I feel I’m a strong candidate for this project as I have significant prior experience with sympy.physics.mechanics fuelled by a strong foundation in dynamics of mechanical systems. I firmly believe that with these ideas that I have laid out, sympy.physics.mechanics will be a more alluring proposition to academicians and dynamicists everywhere.

**References-**
***

[1] http://docs.sympy.org/dev/modules/physics/mechanics/advanced.html#future-features

[2] ‘Principle of Dynamics’ by Donald T. Greenwood

[3]http://en.wikipedia.org/wiki/Newton%27s_laws_of_motion#Newton.27s_second_law

[4]http://en.wikipedia.org/wiki/Euler%27s_laws_of_motion

[5]http://en.wikipedia.org/wiki/Lagrangian_mechanics#cite_note-6