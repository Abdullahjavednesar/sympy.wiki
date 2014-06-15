Currently, the are two algorithms providing pattern matching in SymPy, the `.match( )` provided by SymPy's core and the unify module. `.match( )` is mathematically aware, while the unification module provides a structural matching.

In the unification module there is no distinction between expression and pattern, there are just two expression and wildcards can be placed in both of them. Unification provides a substitution for the wildcards such as the two expressions become the same, while in ordinary pattern matching wildcards can be only in the pattern, not in the expression.

In both modules, the matching acts on the whole expression, not on subexpressions. Wolfram Mathematica has a powerful matching and term rewriting system, which acts on expression trees by matching subtrees of expressions.

## General idea

The idea about a new pattern matching is to provide matching on subtrees, enabling more options to be available on wildcards (such as optionality, types allowed to be matched, assumptions on wildcard, filtering conditions, information on whether it has to be o node or a subset of a node's children).

Unification is not needed, most cases involve an expression without wilds, and rules to rewrite it or find subexpressions.

There should be minimal mathematical sensitive behavior, provided by the canonicalization of the pattern. For example the pattern `w+x` should match `x+y` yielding `{w: y}`, even if the order is not the same. It is better to avoid all complications derived by the mathematically-sensitive pattern matcher in SymPy's core, that means, `w1*z` matched against the expression `y` should return `{}` (no match), and not expressions such as `{w1: y/z}`. The only mathematical sensitive operations should be the canonicalizations of the pattern and the expression, after that only structural matching should happen.

For a mathematically sensitive pattern matcher, there should be support to construct advanced patterns, such as `OR` expressions along the pattern tree.

# Proposals

## Wildcard objects

Create wildcard objects such as

* WildNode ==> matches a tree node.
* WildSequence ==> matches a tuple of node siblings.

For example
```
>>> wn1 = WildNode('wn1')
>>> wn2 = WildNode('wn2')
>>> ws = WildSequence('ws')
>>> match(f(x, y, z), wn1(x, y, wn2))
{wn1: f(x, y, z), wn2: z}
>>> match(f(x, y, z), f(ws, wn1))
{ws: (x, y), wn1: z}
>>> match(f(x, y, z), ws)
{ws: f(x, y, z)}
>>> match(f(x, g(y, z), w), g(ws))
{ws: (y, z)}
```

Example: replace all occurrences of `w_*conjugate(w_)` by `abs(w_)**2`

```
>>> replace(sin(u*conjugate(u))+exp(a+z*o*conjugate(o)), {wn1*conjugate(wn1): abs(wn1)**2})
sin(abs(u)**2) + exp(a+z*abs(o)**2)
```
WildNode just matches a single node, not a sequence:
```
>>> replace(u*o*conjugate(u*o), {wn1*conjugate(wn1): abs(wn1)**2})
u*o*conjugate(u*o)
```
WildSequence would work in this case:

```
>>> replace(u*o*conjugate(u*o), {ws*conjugate(ws): abs(ws)**2})
abs(u*o)**2
```