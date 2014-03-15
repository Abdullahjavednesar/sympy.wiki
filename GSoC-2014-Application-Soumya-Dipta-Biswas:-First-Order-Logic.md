# lscpu
Name: Soumya Dipta Biswas<br/>
University: Birla Institute of Technology and Science,  Pilani<br/>
Branch: M.Sc. (Tech.) Information Systems<br/>
Email: sdb1323@gmail.com<br/>
Github: SDB1323

# man self
I have been using python for almost 2 years now and feel quite at home with it. I started using python to create proof of concept for my projects, but gradually switched to it full time. I am also quite comfortable with C, C++, Java, (common) lisp and with PHP, JavaScript and family. I use Ubuntu x.04 (currently 13) and upgrade my OS once a year. I am new to git but have got a good hang of it over the past couple of months while working with SymPy. I switch between sublime, gedit and idle depending upon the type of task at hand.

I have studied logic previously in Logic in Computer Science course. I have also been the teaching assistant for the course last semester and am currently the assistant for Data Structure and Algorithms. I have spent a good amount of time with the concepts of logic, propositional and predicate alike, and find the field genuinely interesting.

# git log
All of my contributions have been to sympy.logic. While none of my PRs have yet been merged, I will make it a point to get them merged as soon as possible.
* Add Semantic Tableaux for SAT Solving [#2964](https://github.com/sympy/sympy/pull/2964)
* Improve pl_true [#2964](https://github.com/sympy/sympy/pull/2964)
* Add support for Equivalent with multiple arguments [#2869](https://github.com/sympy/sympy/pull/2869)
* Add Tseitin Transformation for overall faster SAT solving [#2852](https://github.com/sympy/sympy/pull/2852)
* Fix the wrong result given by the Propositional Knowledge Base [#2830](https://github.com/sympy/sympy/pull/2830)
* Add function to check validity of formulas [#2830](https://github.com/sympy/sympy/pull/2830)

# from \_\_future\_\_ import plan
## Abstract
This proposal deals with extending the existing module for propositional logic and creating a new module for First Order Logic (FoL). The extension to the propositional module is in the form of faster and more memory efficient algorithms and making the module ready for use by the assumption system. Currently, there exists no support for FoL in SymPy. My idea is to lay down a basic architecture for the same and implement all its essential algorithms and move towards an inference system.

## Implementation
### PROPOSITIONAL LOGIC
### Conversion to Normal Forms (cnf, dnf)
Redundancy free (without calling simplify) conversion to the Conjunctive/Disjunctive Normal Form.
Removes problems like:
```
>>> to_cnf((a & b) | (~a & ~b)) == (~a | b) & (a | ~b)
False
>>> to_cnf((a & b) | (~a & ~b))
And(Or(Not(a), a), Or(Not(a), b), Or(Not(b), a), Or(Not(b), b))
```
Uses iterative manipulation of sets of literals instead of recursion over formula, hence significantly faster and eliminates function call overhead.

### Negation Normal Form
Check if the formula is in [NNF](http://en.wikipedia.org/wiki/Negation_normal_form) `is_nnf(expr)` <br/>
Convert to NNF `to_nnf(expr)`. This is just a wrapper function for eliminate_implications. In Sympy, formulas not containing (bi)implications are implicitly in NNF.
```
>>> is_nnf(a >> b)
False
>>> to_nnf(a >> b)
Or(Not(a), b)
```

### Logical Equivalence
`is_equivalent(expr1, expr2, … )` returns if the given expressions are [logically equivalent](http://en.wikipedia.org/wiki/Logical_equivalence). This is different from Equivalent as it returns the results instead of wrapping the arguments with the Equivalent operator
```
>>> is_equivalent(expr, to_cnf(expr), to_dnf(expr))
True
>>> is_equivalent(eliminate_implications(expr), expr)
True
```

### Pretty Print
Prints the formula using ~, &, |, >> instead of the usual function notation.
```
>>> pretty_print(And(Or(Not(a), a), Or(Not(a), b), Or(Not(b), a), Or(Not(b), b)))
(~a | a) & (~a | b) & (~b | a) & (~b | b)
```

### Formula Tree
Generates the formula tree from a given formula.

### Formula Generator
Generates random propositional expressions especially for use in testing
`generate_formula(num_var, num_clauses, operators=[Not, And, Or, Implies, Equivalent])`

### Entails
Checks whether a set of premises [entails](http://en.wikipedia.org/wiki/Logical_consequence) a particular formula `entails(formula, formula_set={})`. When the formula set is empty, the function returns True if the formula is valid.
```
>>> entails(a, {a >> b, b >> c})
False
>>> entails(a >> c, {a >> b, b >> c})
True
>>> entails(a >> (b >> a))
True
```

### Eliminate Redundant Clauses
SymPy quite adeptly handles redundancy of the form A op A but not of the form A op Not(A). The idea is to evaluate expression of the form A op Not(A) and return True (Or) or False (And).
```
>>> (A & ~A) | (A & B)
A & B
>>> (A | ~A) & (A & B)
A & B
```

### Espresso
Currently, simplification is performed using [Quine-McCluskey algorithm](http://en.wikipedia.org/wiki/Quine%E2%80%93McCluskey_algorithm), which is a big improvement over K-Maps. However, the algorithm is “practical only for functions with a limited number of input variables and output functions”. The [Espresso algorithm](http://en.wikipedia.org/wiki/Espresso_heuristic_logic_minimizer#Espresso_algorithm) is efficient both in terms of time and space and is the minimization standard on most logic synthesis modules.

### SAT Solver
Implement a new SAT solver to speed up the satisfiability checking process. Implementing [MiniSat](http://minisat.se/) would be a good idea as it is both lightweight and efficient. This is a major undertaking and will require significant amount of implementation and testing time.

### FIRST ORDER LOGIC:
### Terms, Predicates and Quantifiers
```
# Constants
>>> socrates = constant(“socrates”)

# Variables
>>> X, Y = variable(“X Y”)

# Functions
>>> father = function(“father”)

# Predicates
>>> F, G = predicate(“F G”)
>>> KNOWS = predicate(“KNOWS”, arity=2)
>>> KNOWS(father(socrates), socrates)
KNOWS(father(socrates), socrates)

# Quantifiers
# Universal Quantifier (A)
>>> MAN, MORTAL = predicate(“MAN MORTAL”)
>>> A(X, MAN(X) >> MORTAL(X))
A(X, Implies(MAN(X),  MORTAL(X)))

# Existential Quantifier (E)
>>> Q, R = predicate(“Q R”, arity=2)
>>> A(X, Q(X, Y) >> E(Y, R(X, Y)))
A(X, Implies(Q(X, Y), E(Y, R(X, Y))))
```

### Implement Equivalences
Convert all formulas to similar forms using (Propositional and) First Order Equivalences
```
>>> ~A(X, MAN(X))
E(X, Not(MAN(X)))
>>> ~E(X, MAN(X))
A(X, Not(MAN(X))
>>> A(X, F(X)) & A(X, G(X))
A(X, And(F(X), G(X)))
>>> E(X, F(X)) | E(X, G(X))
E(X, Or(F(X), G(X)))
>>> A(Y, A(X, F(X) >> G(Y)))
A(X, A(Y, Implies(F(X), G(Y))))
```

### Ground, Closed
Returns whether the given formula is ground (does not contain variables) or closed (does not contain free variables)
```
>>> is_ground(MAN(socrates))
True
>>> is_ground(A(X, MAN(X) >> MORTAL(X)))
False
>>> is_closed(A(X, MAN(X) >> MORTAL(X)))
True
>>> is_closed(A(X, KNOWS(X, Y)))
False
```

### Free, Bound
Returns whether the a variable in the given wff is free (variable is not in scope of quantifier) or bound (not free)
```
>>> is_free(X, A(X, Q(X, Y) >> E(Y, R(X, Y))))
False
>>> is_free(Y, A(X, Q(X, Y) >> E(Y, R(X, Y))))
True
>>> is_bound(Y, A(X, Q(X, Y) >> E(Y, R(X, Y))))
True
```

### Prenex Normal Form
Checks if the given formula is in [Prenex Normal Form](http://en.wikipedia.org/wiki/Prenex_normal_form)
```
>>> is_pnf(A(X, E(Y, F(X) >> G(Y))))
True
>>> is_pnf(A(X, F(X)) >> E(Y, G(Y)))
False
```
Converts formulas into PNF. All (bi)implications are removed followed by repeated application of laws of equivalences to bring all the quantifiers to the beginning of the formula.
```
>>> to_pnf(A(X, F(X)) >> E(X, G(X)))
E(X, Or(Not(P(X)), Q(X)))
```

### Skolem Normal Form
Checks if the given formula is in [Skolem Normal Form](http://en.wikipedia.org/wiki/Skolem_normal_form)
```
>>> U, Z = variable(“U Z”)
>>> S = predicate(“S”, arity=3)
>>> expr = E(X, A(Y, A(Z, E(U, ~R(X, Z) & ~R(Y, Z) & S(X, Y, U)))))
>>> is_snf(expr)
False
```
Converts formulas into Skolem Normal Form. The formula is converted to PNF, then the variables associated with existential quantifier are replaced with a constant or with a skolem function.
```
>>> to_snf(expr)
A(Y, A(Z, And(Not(R(c, Z)), Not(R(Y, Z)), S(c, Y, f(X, Y)))))
```
where c is a constant and f is a skolem function generated by the function (on the lines of numbered symbol)

### Conjunctive/Disjunctive Normal Form
Returns the Conjunctive/Disjunctive Normal Form of the given formula. The formula is converted to Skolem Normal Form followed by dropping of the universal quantifiers and distributive law is repeatedly applied. This normal form is not strictly equivalent to the original formula, but is definitely equisatisfiable.
```
>>> to_cnf(expr)
And(Not(R(c, Z)), Not(R(Y, Z)), S(c, Y, f(X, Y)))
```

### Substitution
Substitutes a given variable with a specified term
```
>>> a = constant(“a”)
>>> f = function(“f”)
>>> substitute(F(X) | G(X), {X: f(a)})
Or(F(f(a)), G(f(a)))
```

### Unification
Returns the Most General Unifier (MGU) of a given set of clauses using disagreement set algorithm. Returns False if unification is not possible.
```
>>> g, h = function(“g h”)
>>> mgu(R(f(a), g(X)), R(Y, Y))
False
>>> mgu(S(a, X, h(g(Z))), S(Z, h(Y), h(Y)))
{X: h(Y), Y: g(a), Z: a}
```

### Resolution
Uses [resolution](http://en.wikipedia.org/wiki/Resolution_%28logic%29#Resolution_in_first_order_logic) to determine whether the given set of formulas are satisfiable or not.
```
>>> H, I = predicate("H I")
>>> formula_set = {~F(X) | G(X), ~F(X) | H(X), F(a), I(a), ~I(X) | ~H(X)}
>>> resolution(formula_set)
False
```

### Entailment
Returns whether a formula is entailed by (logical consequence) of a set of formulas `entails(formula, formula_set={})`. When the formula set is empty it returns the validity of the given formula.
```
>>> formula_set = {A(X, F(X) >> (G(X) & H(X))), E(X, F(X) & I(X))}
>>> formula = E(X, H(X) & I(X))
>>> entails(formula, formula_set)
True
```

### Logical Equivalence
Similar to its propositional counterpart, returns whether the given formulas are equivalent `is_equivalent(expr1, expr2, ...)`

### Interpretation
Returns the interpretation of the formula under the given assignment. To maintain consistency with pl_true, the function is `fol_true(expr, domain, constant_map, function_map, predicate_map)`
```
>>> expr = A(X, F(X) >> Q(f(x), a))
>>> domain = {1, 2}
>>> constant_map = {a: 1}
>>> function_map = {f: {(1): 2, (2): 1}}
>>> predicate_map = {F: {(1): False, (2): True}, Q: {(1,1): True, (1,2): True, (2,1): False, (2,2):True}}
>>> fol_true(domain, constant_map, function_map, predicate_map)
True
```
The above method, while necessary to include, is not a very user friendly method for interpretation/ model checking. A better idea is to do something like the following along with the above.
```
>>> def even(x):
        return x % 2 == 0
>>> def not_greater(x, y)
        return x <= y
>>> fol_true(domain, constant_map, function_map, {F: even, Q: not_greater})
True
```
The same approach can be used for function_map. The given function computes all the values based on the domain and uses those values to determine the value of the formula under the given interpretation.

### Semantic Tableaux
Find the satisfiability of a given formula using the [Semantic Tableaux](http://en.wikipedia.org/wiki/Method_of_analytic_tableaux#First-order_logic_tableau).
```
>>> semantic_tableaux(A(X, R(X) & ~(Q(X) >> R(X))))
False
>>> semantic_tableaux(A(X, F(X)) >> E(X, G(X)))
True
```

### Knowledge Base and Inference Engine
Create a Knowledge Base capable of adding facts and clauses and querying those efficiently. The final idea is to create a inference engine for FoL which supports prolog style reasoning.
```
>>> KB = FoL_KB()
>>> m, f, c1, c2 = constant("m f c1 c2")
>>> X, Y, Z = variable("X Y Z")
>>> parent, mother, father, sibling = predicate("parent mother father sibling", 2, KB=KB)
>>> mother(m, c1)
>>> father(f, c1)
>>> father(f, c2)
>>> parent(Z, X) & parent(Z, Y) >> sibling(X, Y)
>>> sibling(X, Y) >> sibling(Y, X)
>>> father(X, Y) | mother(X, Y) >> parent(X, Y)
>>> query(sibling(c1, c2))
True
```
To implicitly add facts and clauses to the KB, I plan on adding KB as a part of the predicate and modifying \__call\__() accordingly. The current assumption system uses an inference engine for propositional logic with forward chaining and RETE. Will study the existing system and if possible modify and extend the same to support FoL ([RETE with Quantifiers](http://en.wikipedia.org/wiki/Rete_algorithm#Existential_and_universal_quantifications)). I am yet to work out the exact implementation details for this functionality, but will definitely do so during the community bonding period.

## Timeline
### Community bonding Period:
I plan to use this period to fill the gaps in my proposal and chalk down the exact implementation details of all the modules to be added.
* Understand the implementation of ESPRESSO algorithm
* Write basic code for minisat (so that during GSoC I can work on optimization and debugging)
* Find out the parts in the propositional module (and core) that can be reused (with minor modification) for FoL
* List the modifications to be made to the core and find out if that would break compatibility.
* Study the inference engine present in assumption system extensively and work out the exact requirements and implementation details for the inference engine.

### WEEK 1-3:
Start off by extending the propositional module with some small functions, which should take a couple of days. However Espresso and (esp.) SAT solver would take about a good amount of time for implementation and through testing.
* to_cnf, to_dnf
* is_nnf, to_nnf
* logical equivalence
* Pretty Print
* Formula Tree
* formula generator
* Entailment
* Remove redundant clauses from And/Or
* Espresso
* SAT Solver (minisat)

### WEEK 4-6:
Implement the basic class hierarchy of FoL. This will probably take more time than anticipated because of the integration of with SymPy core and assumption system. Additionally this will have to be built on top of the propositional module and all the existing functions will have to be extended to support FoL syntax and rules.
* Quantifiers
* Predicates
* Functions
* is_ground, is_closed, is_free
* Equivalences

### WEEK 7-9:
Once the base for FoL is complete, focus will be on implementing associated algorithms. All the functions below gradually build towards deriving logical inferences.
* Prenex Normal Form
* Skolem Normal Form
* CNF, DNF
* Substitution
* Unification, MGU
* Resolution
* Entailment
* Logical Equivalence

### WEEK 10-12:
Once all the basic functionalities are in place, more advanced algorithms can be implemented. Both the Semantic Tableaux and FoL Knowledge Base will require sufficient amount of time for an efficient implementation.
* Interpretation
* Semantic Tableaux
* Knowledge Base, Inference Engine

### WEEK 13:
The final week is for finishing pending work (if any), go over the documentation and get the PRs merged into master