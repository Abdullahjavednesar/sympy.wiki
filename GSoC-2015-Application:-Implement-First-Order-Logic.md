
Note: This is close to the final draft. Please give feedback in the mailing list :)




# SymPy - Implement First-Order Logic


# Person

I have a Master's degree (with thesis) from an AMS ranked "tier-1" school. (Will post personal info to Melange)


# Programmer

I learned SymPy in an academic course on symbolic computation. I am new to git, but I have used SVN at work. I use vim and Linux Mint. My preferred scripting language is Python. My preferred language for optimized code is C.

I have programmed in academia and professionally. In academia, I had assignments in C, C++, Python, Mathematica, and Matlab. Professionally I programmed in C++ and Python, and my projects included nuclear reactor simulators, computer vision for robotic surgery, and apps for Robot Operating System.

Python is my preferred scripting language. I have used it professionally and in coursework. Python's best features are the open source license, clean syntax, and many libraries. And of course, SymPy is very elegant. I have done some interesting things in Python, for example, I have built many Python classes, and I have used Ctypes and Cython.

My favorite thing about SymPy is symbolic calculations. For example, during my Master's degree, I wrote the following functions to calculate spherical harmonics symbolically (I believe something similar is now implemented in SymPy):

    #Define Legendre functions
    def Pm(n,m,mu):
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

I am qualified to complete this project because of my academic and employment history. I fell in love with Mathematical Logic a year ago. But my courses have been in Pure Math, which lacks programming assignments. I look forward to finally implementing what I have been studying. I will invest my whole Summer to this project at 40+ hours per week (actually, I expect to work 80 hours per week).


# Project

## Introduction

SymPy is well suited to support many types of logic. SymPy's symbols can represent Logic symbols. SymPy's Expression Trees can be used to build objects such as formulas and terms. SymPy's subs() function is useful in some First-Order Logic inference. SymPy's printing system is useful in pretty printing formuals, as well as exporting to other theorem provers such as Coq. SymPy's Logic Module provides a good foundation to generalize to arbitrary logics. The SymPy Logic GSoC project from 2014 provides many implemented functions and good ideas.

The goal of this GSoC project is to write a generic SymPy Logic Module which allows implementing arbitrary Propositional and First-Order Logics, and perhaps others.

Logic is elegant - one needs only to define objects and operations from objects to an object. For example, Propositional Logic objects are formulas ("well-formed formulas"), and operations are inference steps such as modus ponens [1], which takes two formulas and returns a formula, schematically,

     P>>Q P 
    --------
       Q    

(where the top two formulas logically infer the bottom. In SymPy, the code will be

    >>> P,Q,R,S = symbols('P,Q,R,S')
    >>> modus_ponens = Rule( [P>>Q,P] , Q )
    >>> modus_ponens( [R,R>>S], S)
    True

Modus ponens is an inference step in both Propositional logic and First-Order Logic. Implementing the above is the mid-term goal of this GSoC.

With objects and operations on these objects, many proof methods can be implemented. For example, Sequent Calculus methods, Tableaux methods, and Resolution methods all have operations based on these types of rules. Furthermore, normal forms, such as CNF, DNF, NNF, PNF, Herbrand form, and Skolem form can also be created by these operations(!). Because, after all, these operations take formulas to formulas, just like modus ponens does. I will implement the Sequent Calculus method, and I hope to have time implement Resolution and Tableaux methods. And I hope I have time to implement transformations to normal forms.

The goal of this GSoC project is to (1) build the underlying logic objects such as terms and formulas, (2) allow defining arbitrary operations (inference rules) on those objects such as modus ponens, (3) prove some fun theorems in Propositional Logic and in First-Order Logic, and (4) parse and print these rules, logics, and proofs for use with other theorem provers such as Coq. Although this project only promises Propositional Logic and First-Order Logic, I hope to have time at the end to implement other logics.

[1] https://en.wikipedia.org/wiki/Modus_ponens



## 1. Building Objects

SymPy provides a great foundation to build alphabets and objects. SymPy's existing Logic Module supports Propositional logic formulas, "and", "or", "implies", "equivalent", and "equals". The First-Order Logic alphabet will also need quantifiers "forall" and "exists", as well as an arbitrary number of relation symbols, function symbols, constant symbols, and variable symbols. Fewer symbols can be used, but these extended symbol sets allow formulas to remain intuitive. And some symbols can be eliminated once the terms and formulas are built.

### Propositional Logic Objects

Objects such as formulas and terms can be built with SymPy Expression Trees. In propositional logic, formulas will be built as follows:

    >>> phi,psi = symbols('phi,psi')
    >>> formula1 = Or(phi,psi)
    >>> formula2 = And(phi,Not(phi))

Note that zeta (above) is obviously false, but must exist symbolically.


### First-Order Alphabet and Objects

First-Order Logic requires symbols for variables, constants, functions, and relations. Terms are either (i) constants, (ii) variables, or (iii) functions followed by terms

    >>> c,d = Constants('c,d')
    >>> x,y = Variables('x,y')
    >>> isinstance(c,Term)
    True
    >>> isinstance(x,Term)
    True


Functions are a function symbol followed by some number of terms. Similarly for relations.

    >>> myFunc = Function('f',(a,x,y))
    >>> myRel = Relation('R',(c,myFunc))
    >>> isinstance(myFunc,Term)
    True
    >>> isinstance(myRel,Formula)
    True
    >>> isinstance( And(myRel,Eq(myFunc,y)) , Formula)
    True

Quantifiers are built from a variable and a formula.

    >>> myQuantifier = Forall(x,myRel)
    >>> isinstance(myQuantifier,Formula)
    True


### Objects Needed for Proofs

Additional objects may be needed for proofs. I will use Python lists for the proof method of sequents. The tableaux method requires a tree of formulas. I hope I have time to implement the tableaux method, because it is elegant.






## 2. Operations On Objects

Logics (e.g. Propositional and First-Order) use operations (inference rules) to derive new formula from existing formulas. These rules are used when proving theorems and when converting formulas to a normal form.

The goal of this GSoC project is to define arbitrary rules(!). And then to build arbitrary Logics from sets of these rules(!). Define the class Rule. Modus ponens and double negation are defined as follows:

    >>> P,Q = symbols('P,Q')
    >>> modus_ponens = Rule( (P>>Q,P) , Q )
    >>> double_negation = Rule( (Not(Not(P)) , P )

Schematically, modus ponens is above and doubel negation is:

      ~~P 
    --------
       P    

Note that double negation is obvious, but is 100% necessary to teach a computer how step forward in a proof.

Next, define a logic as a set of these rules:

    >>> my_logic = (double_negation,modus_ponens)

Finally, prove a new formula in this logic:

    >>> my_axioms = (And(P,Q), Or(Not(P),Q))
    >>> formula_to_prove = OR(P,Q)
    >>> my_proof = Prove( my_logic, my_axioms, formula_to_prove )

where the proof method may be method of sequents, method of Tableaux, method of Resolution, etc. I will implement method of Sequents, and I hope time allows me to implement others.

Based on these steps, one can verify a proof:

    >>> verifyProof(my_logic, my_axioms, my_proof)

### Some notes:

 - Some rules require iterating over an arbitrary sized formula, and will need to be defined as Python functions.

 - Automatic theorem proving faces an exponentially growing search for the steps to a proof, so complicated theorems are impractical to prove. Some methods are faster for certain theorems. I hope to implement methods of tableaux and resolution. I am just a Pure Math student so I am not familiar with the heuristics yet.




## 3. Prove Some Theorems

This part should be easy, but may rewire lots of debugging. 


### Propositional Logic

Build a Propositional Logic rule as follows:

    >>> P,Q = symbols('P,Q')
    >>> modus_ponens = Rule( (P>>Q,P) , Q )

Prove a theorem from this logic:

    >>> formula_to_prove = Q
    >>> my_axioms = []
    >>> my_proof = Prove( modus_ponens, my_axioms, formula_to_prove )

This will be a one-step proof, namely, just apply the modus ponens rule.


### First-Order Logic

Define a complete set of 11 rules from classical First-Order logic [1].

    >>> P,Q,R = symbols('P,Q,R')
    >>> t,s = Term('t,s')
    >>> x,y = variables('x,y')
    >>> assumption     = Rule( [] , Q )
    >>> antecedent     = Rule( [Q] , Q )
    >>> cases          = Rule( [(P,Q),(~P,Q)] , Q)
    >>> contrapositive = Rule( [[~P,Q],[~P,~Q]] , P )
    >>> or_intro_ant   = Rule( [[P,R],[Q,R]] , [P|Q,R] )
    >>> or_intro_suc1  = Rule( P, P|Q )
    >>> or_intro_suc2  = Rule( P, Q|P )
    >>> exist_intro_ant= Rule( [P.subs(y,x),Q] , [Exists(x,P), Q] )
    >>> exist_intro_suc= Rule( P.subs(y,x) , Exists(x,P) )
    >>> equals         = Rule( [], Eq(t,t) )
    >>> substitution   = Rule( P.subs(t,x), [t=t', P.subs(s,x)] )
    >>> first_order_logic = (assumption, antecedent, cases, contrapositive, or_intro_ant, or_intro_suc1, or_intro_suc2, exist_intro_ant, exist_intro_suc, equals, substitution)


### Prove a theorem First-Order Logic Theorem

Define Group Theory axioms (using strings for intuitive demonstration), and prove a formula as follows:

    >>> e = Constants('e')
    >>> x,y,z = Variables('x,y,z')
    >>> plus = Function('+',(x,y))
    >>> group_theory_axioms = ( '∀x∀y∀z(x+y)+z=x+(y+z)','∀xx+e=x','∀x∃yx+y=e' )
    >>> formula_to_prove = ('∀x∃yy+x=e')
    >>> my_proof = Prove( first_order_logic, group_axioms, formula_to_prove )

Note that this proof actually requires 34 inference steps, each using a rule of first-order logic.

[1] Ebbinghaus, H.D., Flum, J., Thomas, W., Mathematical Logic Second Edition, New York: Springer, 1996.



## 4. Printing, Parsing, and Exporting

SymPy's Printing System will allow printing symbol strings nicely to Latex. Also, I will make an interface to parse and export for use with other theorem provers such as Coq.



## If I Have Enough Time (Electives)

I hope to implement other logics which are not more general than first-order logic. This should be simple with the interface above.

I hope to transform formulas to different forms by operating on the formulas with rules. These different forms are useful for various proof methods. For example, the Resolution proof method uses formulas in conjunctive normal form (CNF) and in Skolem form. The Tableaux method requires the formula in Skolem form and in negation normal form (NNF). Herbrand form is required to apply Herbrand's theorem. Prenex normal form (PNF) is an intermediate step in many tranformations.

I hope I have time to implement other proof methods using the above Rules class. The Resolution method iteratively applys one resolution rule. The Tableaux method applys rules to break down each connective into its constituent parts eventually get to atomic formulas.

Model theory looks at structures, for example, a group structure is an underlying set with a binary function and a constant. I hope to build structures, such as group structures, and test them against group axioms. Of course tests only finish for finite structures.

I hope to implement Second-Order Logic, but this requires more general objects, namely, symbols can represent sets. I will think about this.




# Timeline

May 29: Expand alphabet to that of first-order logic.

June 5: Define Classes for Terms and Formulas. Create arbitrary terms and formulas. Debug.

June 12: Define Rules class.

June 19: Write rules, debug Rules class.

June 26: Apply rules to formulas. Prepare and submit mid-term evaluation.

July 3: Implement method of sequents to automate proof steps using rules.

July 10: Debug previous task.

July 17: Test proving actual theorems in group theory. Debug.

July 24: Elective. Perhaps create an interface to define mathematical structures.

July 31: Elective. Perhaps create tests for whether a structure satisfies a sets of formulas.

Aug 7: Elective. Perhaps define translations to various canonical/standard/normal forms (e.g. Skolem normal form)

Aug 14: Elective, Perhaps write fun tutorials with actual interesting mathematical theorems, e.g. from group theory.

Aug 21: Clean up. Pencils down.


