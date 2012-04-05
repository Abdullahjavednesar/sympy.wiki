This page aims to document the vision and, to a lesser extent, the usage of a commutative algebra module I am currently working on.

# Introduction
Let's begin by defining some terms. First of all, "commutative algebra" here means: computational aspects of the study of commutative unital rings and their modules. The question then is, what rings? What modules? For this I shall be using the term "constructed", which is going to be recursively defined later. So the commutative algebra module will work with "constructed" modules and "constructed" rings. It aims to, for such modules, "construct" various operations of commutative algebra. For example, the tensor product of two constructed modules can be constructed, etc.

**"Axioms" for construction**

- Any field implemented in the polys module is constructed, as a ring.
- If `K` is a constructed field and `O` is a monomial order on `x_1, ..., x_n`, then the ring associated to `O` in `K(x_1, ..., x_n)` is constructed.
- If a ring `R` is constructed, then so is any free module of finite rank over it.
- If a module `M` is constructed, so is any finitely generated submodule by giving generators.
- If a module `M` and a submodule `N` are constructed, then so is their quotient module.
- If a ring `R` and an ideal `I` are constructed (ideal constructed as a module), then so is the quotient ring `R/I`.

Some remarks: being associated to `O` means that the ring consists of fractions where the denominator as leading monomial `O`. Hence in particular `K[x_1, ..., x_n]` is constructed, and so are certain localisations of it. It is easy to see that all constructed rings are Noetherian, and a module over a constructed ring is constructed iff it is finitely presented with explicit generators.

# Examples and use cases
The most basic question in computational commutative algebra is submodule membership: if `M` is a constructed module and `N` is a (constructed) submodule, given \(x \in M\), decide if \(x \in N\). (This can be done by groebner basis computations.) Even this most basic question can be formidable to impossible to do by hand: what is the smallest power of \(x\) that is contained in the ideal \((x^5-y^5, y^5-z^5, z^5-x^5, x^4*y + x^4*z + y^4*z)\)? This can be tested as follows (syntax not currently implemented - see modules test cases for equivalent example in module language):

    >>> R = QQ[x, y, z]
    >>> I = R.ideal(x**5 - y**5, y**5-z**5, z**5-x**5, x**4*y + x**4*z + y**4*z)
    >>> I.contains(x**12)
    False
    >>> I.contains(x**13)
    True

The more general question if any power of \(x\) is contained in \(I\) and can be answered by ideal saturation (not yet implemented).

Another example is homological algebra: using groebner bases, free resoltions of constructed modules can be computed to any desired length. This in turn allows computation of left derived functors, like Ext and Tor. Also the free resolutions contain much information in themselves, and can be inspected in detail using `pager_print`.

To be continued.

# What now?
The real aim of all of this is to be able to do computational algebraic geometry. However, this is still a long way away.