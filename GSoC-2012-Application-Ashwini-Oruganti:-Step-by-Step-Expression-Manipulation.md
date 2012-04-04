#GSoC 2012 Application: Ashwini Oruganti

**Title:** SymPy: Step-by-step Expression Manipulation
 
**Student:** Ashwini Oruganti 

**Abstract:** My proposal concerns with adding a heuristic support for Step-by-Step Expression Manipulation in SymPy, a computer algebra system written and executed in Python. I plan to design and implement a framework for the system, such that the UI and the manipulations are fairly isolated and adding and removing rules from the system is simple, which will help apply the step-by-step manipulation support to more features of SymPy.


##Name and Contact Info
**Name:** Ashwini Oruganti  
**Email:** ashwini.oruganti@gmail.com  
**IRC:** ashfall on freenode  
**Github username:** ashfall  
**University:** Manipal Institute of Technology, Manipal (India)  
**Course:** Bachelor of Engineering (Computer Science and Engineering)  

##Synopsis

My proposal is to implement Step-by-step Expression Manipulation in SymPy.

The idea behind this project is to enable the user to see the steps involved in solving problems using SymPy, the way we do dry runs manually, i.e. re-implementing the basic "by hand" algorithms, so that you can determine exactly what steps are used. For example, in case of evaluating higher order derivatives, display the result of the first order derivative at each step. But we must also avoid problems like code-duplication in cases where SymPy works in the way we would too by hand. I plan to implement this as a separate feature, which is operation specific algorithm-wise. 

We need to represent the output in such a way that it is both readable and usable. The readability part is easy, what's tricky is the usability part. We could store each step in an object (auto-name each step as step1. step2, etc.) that when called, can print the operations occurring in that step and then the user could use it as he finds fit.

Ideally, the way we store this information and the way we print it should be completely separate code. Hence, my plan is to implement the printing system as a separate module that the UI links to once the main manipulation is done. 

A few things to keep in mind while designing this framework are:

* To arrive at the final answer, different steps may apply to the same problem.  For example, in case of integrals, Integral(sin(x)*exp(x), x) can be computed using integration by parts in two different ways.  Clearly the user should be able to pick u and dv to be whatever he wants (even if it doesn't work), but there should be smart defaults as well.

* The user may want to do further operations on each of the steps.
e.g. While computing diff(x*sin(x), x, x), the user might want this as two first order derivatives,  or break it up further and show the product rule and rules for the derivative of x and sin(x) shown. 
Basically, the way intermediate steps of a solution are represented should make them reusable for further analysis.

* A good and effective printing mechanism is important, so that the user can visualize what is going on, which is in fact the whole purpose of the idea.

* The framework must be effectively implemented such that the UI and the work itself are sufficiently separated.
The idea is to start integrating step-by-step manipulation with an operation that is relatively simple, but complex enough to establish functionality.

Differentiation is one such option.  It's simple enough to verify the answer, but at the same time complex enough that the same expression can branch off and be solved in different ways. Differentiation also has the advantage that any rule that can be applied will lead to the same answer.  
e.g. The derivative of x^2 can be computed by using the power rule, or by applying the product rule to x and x, or even the product rule to 1 and x^2.

The important thing is to enable easy addition of new rules to the framework for the system and to make sure that the design is general enough to handle all the cases. My priority is to implement such a design in as simple a way as possible, yet make it effective and useful, so that extending it to more SymPy functions/operations is easier.

As this is a framework I have to start building from scratch, much of my time will be spent in fixing bugs. As I work and play more with the SymPy code, I will also be coming across a few SymPy features that do not act in the way I need them to or show unexpected behavior, and so I will be dedicating time fixing them and making them work. I will also be adding tests and documentation along the way as I proceed with my project.

##Deliverables

By the end of this project, I plan on getting a Step-by-Step Expression Manipulation framework designed and functioning. Since it is a heuristic, I will try to add this features to as many operations as possible, and make it flexible enough for future additions and modifications.

##Framework Design

Please note that this is the initial design I am working on to implement the framework. It will be modified and changed as and when the need arises.

I'm dividing the complete framework into 2 parts:  
1.	The main algorithm to work out step-wise expression manipulation  
2.	The User Interface  

Here's a short description of how I plan to implement each of these:  

1. We can design a data structure (say, OperationStore) that has two components:  
   * a list of ways in which the operation under  can be performed, and   
   * the algorithm to compute a step in each of the ways listed (e.g., in case of differentiation, this will contain (or link to) the implementation of product rule, quotient rule, fdiff(), etc.)  
2. The UI can implemented in the form of a few methods and a data structure (GenerateStep) that contains (or links to) the printing mechanism for a given operation's step.  

The design can work in the following manner:  

1. Once an operation is performed, the UI asks the user if he wants the step-wise solution to be printed. If yes, go to Step 2, else exit the UI.  
2. Determine the operation that is to be performed and map this through a method to the list in the OperationInfo that contains the possible ways to solve it. Return this list to the UI.  
3. Ask the user which way he wants to follow to generate the step-wise solution. Store this in GenerateStep.   
4. GenerateStep uses this information and sends it to OperationInfo to generate each step (We can design another StoreStep here that stores a step - for its usability) and send the step stored in GenerateStep to a printing mechanism (PrintStep). Return control to the UI.   
5. Ask the user if he wants to do any further operations on the current step. If yes, branch off, perform the necessary actions on the step, and return control to UI.  
6. Ask the user if he wants to generate the next step. If yes, repeat Steps 4 and 5. If no, exit.  

##Timeline

My End-Semester Examinations end on May 26 and I'll be travelling back home till May 28. Hence, I'm planning the work starting from May 29. Although I won't be able to work much till my classes end, throughout the project, I will be fully dedicated to the same and will be working 40 hours a week.

I will be starting out by making this heuristic work for differentiation, and at the same time, make the framework general enough to add new rules.

Below is a tentative schedule for the implementation of my project, though I stress on the "tentative" bit as I will be adjusting the same as per the demands of the modules during the coding phase.

#####May 29 - June 3 :

Explore the SymPy code base and understand how WolframAlpha deals with step-wise manipulations. Look through TI 89'Symbolic Math Guide'[10], and discuss some design and implementation specific details with the mentor.

#####June 4 - June 10 :

Start implementing. Design the data structures used to store the list of ways in which an operation can be performed and work on the algorithm to compute steps in each of the listed ways. (for differentiation)

#####June 11 - June 23 :

Finish implementation, code, get it reviewed. (For differentiation)

#####June 24 - June 30 :

Work on the UI design. Discuss with mentor.

#####July 1 - July 9:

Implement and code the main UI. Test and debug.

#####July 13:

**Midterm Evaluation**

#####July 14 - July 21:

Work on the printing mechanism. Discuss and implement code.

#####July 22 - July 30:

Link all the modules. Test and debug.

#####July 31 - August 10:

Test and debug. Generalize the code, add new rules, improve documentation.

#####August 11 - August 19:

Fix any remaining issues. Extend this functionality to more operations.

I hope to continue working with SymPy after the Google Summer of Code 2012 program, and keep contributing and improving its features.

I will be documenting and pushing the code upstream as I write it, regularly.


##Biographical Information  

I am a second year BE (Computer Science and Engineering) student at Manipal Institute of Technology, India. Relevant courses taken: Data Structures, Differential Calculus.

I plan on devoting my entire summer to this project. I don’t have any other commitments during the summer, and will be able to work a standard 40 hour week for the coding period. I hope to continue contributing to SymPy even after completing Google Summer of Code 2012 program.

I use Linux platform for all my development work and I have been programming since 4 years. Although most of the coding I have done in the past has been in C and C++, I am comfortable with Python and am confident that I’ll be able to work with it. I also know my way around git and am familiar with its various features. I push all of my SymPy work to a GitHub account at [11].  I am also available in the SymPy IRC channel (#sympy on freenode.net)

I was a part on the On-Board Data Handling System of Parikshit[1], a student satellite research team of my University that is working on building a nano-satellite.
My previous open source contributions include a few bugs and patches in Evolution[2] [3] [4] and yakuake [5].

##Relevant Projects

###Sudoku Solver (January 2010)  
A program written in C++ that takes in a Sudoku puzzle as input from the user and prints its solution as the output.

##SymPy Contribution and Patch Requirement
I tweaked examples/beginner to add description and improve code readability (Pull request 1165 [6]). Along the way, I found a bug in the way pprint behaves for Pow[7]. This led to some discussions[8] and I refactored _print_Pow (Pull request 1189 [9]) to add a helper function that takes in separated base and exponent arguments.

##References

[1] http://parikshit.mitsat.org/  
[2] https://bugzilla.gnome.org/show_bug.cgi?id=593449  
[3] https://bugzilla.gnome.org/show_bug.cgi?id=593444  
[4] https://bugzilla.gnome.org/show_bug.cgi?id=593450  
[5] https://bugs.kde.org/show_bug.cgi?id=294051  
[6] https://github.com/sympy/sympy/pull/1165  
[7] http://code.google.com/p/sympy/issues/detail?id=3186  
[8] https://groups.google.com/forum/?hl=en&fromgroups#!searchin/sympy/Fixing$20pprint$20for$20Pow/sympy/eID1Tisciq8/YXyS5iRmedsJ  
[9] https://github.com/sympy/sympy/pull/1189  
[10] http://education.ti.com/educationportal/sites/US/productDetail/us_symguide_89.html  
[11] http://github.com/ashfall/sympy