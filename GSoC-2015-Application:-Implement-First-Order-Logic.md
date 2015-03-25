## TITLE

SymPy - Implement First-Order Logic



## YOU THE PERSON

I have a Master's degree in Math. (Will post personal info to Melange)



## YOU THE PROGRAMMER

I learned SymPy in an academic course on symbolic computation. I am new to git, but I have used SVN at work. I use vim and Linux Mint. My preferred scripting language is Python. My preferred language for optimized code is C.

I have programmed in academia and professionally. In academia, I had assignments in C, C++, Python, and Matlab. Professionally I programmed in C++ and Python, and my projects included nuclear reactor simulators, computer vision for robotic surgery, and apps for Robotics Operating System.

Python is my preferred scripting language. I have used it professionally and in coursework. Python's best features are the open source license, clean syntax, and many libraries. Many scientific computing projects are wrapped to Python. I have done some interesting things in Python, for example, I have built many Python classes, and I have used Ctypes and Cython.

My favorite thing about SymPy is symbolic calculations. For example, during my Master's degree, I calculated spherical harmonics using the functions below:


    #Define Legendre functions
    def Pnm(n,m,mu):
      sympy.var('_mu')
      P = (((1-_mu**2)**n).diff(_mu, m+n)).subs(_mu,mu)
      B = (1/(2**n*factorial(n))*sqrt((2*n+1)*factorial(n-m)/(2*factorial(n+m)))*sqrt((1-mu**2)**m))
      return P*B

    #define spherical harmonics
    def Ynm(n,m,mu,phi):
      return Pnm(n,abs(m),mu)*exp(I*m*phi)/sqrt(2*pi)

    #define complex conjugate of spherical harmonics
    def Ynmc(n,m,mu,phi):
      return Pnm(n,abs(m),mu)*exp(-I*m*phi)/sqrt(2*pi)



## YOU AND YOUR PROJECT

The goal of this project is to implement First-Order Logic in SymPy. This project will enable SymPy to prove theorems in first-order logic. Furthermore, this project will be generic to allow later implementation of other logics, for example, it will allow proofs in the current SymPy Logic Module's Propositional ("Sentential", "Statement") logic.

I am qualified to complete this project because of my academic and employment history. I fell in love with Mathematical Logic a year ago. But my courses have been in Pure Math, which lacks programming assignments. I look forward to finally implementing what I have been studying. I will invest my whole Summer to this project at 40+ hours per week (actually, I expect to work 80 hours per week).

Theorem provers fall into two categories: automated theorem provers and proof assistants. Automated theorem provers unfortunately face an exponential computation time. Proof assistants are partially automated and are commonly used for proof verification. For example, the proof assistant Coq recently gained attention for verifying the Feit-Thompson theorem. After reading some "design and implementation" papers for theorem provers, I noticed that they rely on heuristic tricks. I hope to implement a classical heuristic-free first-order logic as described in [1] and [2]. This general implementation will serve as a foundation for later heuristic tricks.

My summer goal is to generalize the Sympy Logic Module to support first-order logic. This entails (1) supporting the alphabet of first-order logic, (2) defining sets of rules (calculus) to recursively build first-order terms, formulas, and proofs, and (3) creating an interface to prove actual mathematical theorems, e.g. in group theory. This project focuses on first-order logic, but a framework will be generic enough to implement other logics.

The Sympy Logic Module already supports an alphabet with formulas, connectives, and equality symbols. I will add the rest of the first-order symbols: quantifiers, variables, constants, functions, and relations. Although it is possible to use fewer connectives and quantifiers, I hope to retain five connectives (not, and, or, implies, and equivalent) and two quantifiers (forall and exists). This is an intuitive alphabet for formalizing mathematical statements, and symbol eliminations can be performed later if necessary.

The beauty of logic is that objects are built recursively using sets of rules (calculus). The objects of first-order logic are terms, formulas, and proofs. I will define a calculus class which can be subclassed for terms, formulas, and proofs. The calculus of terms has three rules, the calculus of formulas has five rules, and the calculus for proofs has eleven rules. With these rules, SymPy will be able to parse and build arbitrary terms, formulas, and proofs.

Next I will create an interface for proving a formula from a given set of formulas. For example, I hope to prove formulas about groups from the axioms of group theory, and similarly for equivalence relation theory and graph theory.

Time permitting, I hope to create an interface to build real-world structures (eg groups) and check whether they satisfy formulas such as group axioms. I also hope to build functions to put formulas into various canonical/standard/normal forms (e.g. Skolem normal form).



## TIMELINE

May 29: Expand alphabet to that of first-order logic.

June 5: Define a generic calculus class.

June 12: Define calculus of terms.

June 19: Define calculus of formulas.

June 26: Parse and build terms and formulas using their calculus. Prepare and submit mid-term evaluation.

July 3: Define calculus for proofs, excluding quantifiers rules.

July 10: Continue previous task, but include quantifier rules.

July 17: Test proving actual theorems in group theory. Debug.

July 24: Create an interface to define mathematical structures.

July 31: Create tests for whether a structure satisfies a sets of formulas.

Aug 7: Define translations to various canonical/standard/normal forms (e.g. Skolem normal form)

Aug 14: Write fun tutorials with actual interesting mathematical theorems, e.g. from group theory.

Aug 21: Clean up. Pencils down.



## REFERENCES

[1] Ebbinghaus, H.D., Flum, J., Thomas, W., Mathematical Logic Second Edition, New York: Springer, 1996.

[2] Enderton, H.B., A Mathematical Introduction to Logic Second Edition, Academic Press, New York, 2001.
