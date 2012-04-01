___ BASIC INFORMATION ___

Elliot Marshall

University of California, Davis

email: marshall2389@gmail.com

username for all sites: marshall2389


___ SHORT BIO ___

I am a first year graduate student studying dynamics and controls.  My undergraduate education and these first two quarters of graduate school have exposed me to the benefits of computational methods for simulating dynamic systems.  I have some experience with C++, MATLAB, and most recently Python.  Although I am not self-sufficient with Python or GitHub, I enjoy programming and am a quick learner. 


___ CODE SKILLS ___

I have a very basic understanding of the C++ language but have been recently working in Python.  I have been using Python on Mac and Linux systems for the past two months.  My level of expertise does not extend far beyond the basic elements of Python (logic, loops, classes, functions, modules, etc.) but it is enough to understand how most code works.  The work included the use of github, so I am familiar with what github can do but haven't used it enough to feel confident in using many of it's features.  


___ MY PROJECT ___

I hope to add the Euler-Lagrange method for finding dynamic equations of motion to the physics/mechanics SymPy module.  Having different methods for finding the equations of motion for a system becomes important when systems get complicated.  One method may take too long to compute whereas another method runs faster.  I am equipped to work on this topic due to my undergraduate training in mechanical engineering and my two quarters of graduate courses.  Last quarter, in a dynamics class, we learned how to use the Euler-Lagrange (EL) method for finding the equations of motion.  The method gets complicated as the system gets more complicated.  When rigid bodies are used, only ordinary differential equations (ODEs) result from the EL method.  However, when there are flexible bodies present in the system the EL method contains partial differential equations (PDEs).  I hope to first implement the EL method for solving systems of rigid bodies that only deal with ODEs.  The user will be able to specify the format of the outputted equations of motion for use in various other languages.  If the user desires, a simulation can be run completely within Python (using odeint and matplotlib).  This method will have to be tested with many physical scenarios to find bugs.  If I get this running smoothly, then I would like to work on including flexible systems (i.e. working with PDEs).


The summer schedule might look like this:

Week 1: Learn the necessary SymPy functions for solving for the Lagrangian.  Study the Kane's Method code as an example of how to handle the final equations of motion.

Week 2: Begin coding the EL class or function (still undecided about whether to make a class or function).


Week 3: Test the EL method with physical examples and de-bug.

Week 4: Make the method more robust by allowing for different scenarios (i.e. different types of holonomic constraints, forcing functions that are functions of time and system parameters)

Week 5: De-bugging and continuing week 4 work.  Documentation and pull request.

Week 6: Allow for equations of motion to be outputted in various languages.    Study matplotlib and odeint for producing a simulation from outputted equations of motion.

Week 7: Write code for Python simulation.  Make it easy/quick to change system parameters and forcing functions and then run a simulation.

Week 8: Test the method with many known examples and debug.  Documentation and pull request.

Week 9: Study the Euler-Lagrange method as it applies to flexible systems.  Study available SymPy functions for handling PDEs.  Collect physical examples with known solutions to test with later.

Weeks 10-12: Develop a plan for implementing PDE analysis.  Begin coding. Test with examples.  De-bug.  Documentation and pull request.
