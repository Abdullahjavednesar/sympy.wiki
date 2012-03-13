# Parsing

Here are some things related to parsing heuristics, e.g., for use at
http://gamma.sympy.org.  Much of this is adapted from
http://groups.google.com/group/sympy/browse_thread/thread/ac643c2f9676e98d.

## Types of things to parse

These are listed in the order of importance.

- SymPy syntax:  This is probably obvious, but correct SymPy/Python
syntax should always be parsed exactly as it is given.  If the
heuristic parser has ambiguities problems that would prevent this, we
can just preparse with a call to sympify(), and only use heuristics if
that fails.

- Mathematica, Maple, Maxima, etc. syntax. Where they conflict, we
should pick the more popular variant, or if that's nontrivial, we can
just let it decide as a side-effect of the implementation (i.e., leave
the behavior undefined in that case).

- LaTeX.  The ability to parse LaTeX math into something that can be
computed would be very useful.  WolframAlpha has support for this.

- Text based math.  What I mean here is, it should support parsing
things as you would type them in plain text without trying to follow
any kind of set grammar.  Stuff like 3x^2 + 2, d/dx x^2.

- Special symbols: Support stuff like √x or ∫x^2 dx.  Allow, to some
degree, pasting in stuff from the SymPy pretty printer (in particular,
things that are not printed on more than one line, like 3⋅x₃).

- Text based functions:  Stuff like "integrate x^2 dx", "limit x^2
with respect to x as x approaches infinity".

- Natural language processing:  There is a vagary between this and the
last bullet point.  What I mean here is that it tries to guess what is
meant from a plain text description without using a set grammar.  This
could even support stuff like "the integral of x squared with respect
to x".


## Parsing techniques

- **Operator-precedence**:  Somewhat limited (but not as badly as many people
think).  Extending the grammar requires the ability to grasp the concepts of
precedence and associativity.  The parser can easily generate useful error
messages.  Extremely easy to implement.

- **LL(k)**:  Surprisingly limited, it cannot parse any input that starts with
k or more left parentheses; without parentheses, it cannot parse any grammar
that has more than k precedence levels with infix or postfix operators.
Extending the grammar requires the ability to compute the sets of prefixes,
which is moderately difficult and mostly doable in one's head.  The parser has
a hard time generating useful error messages.  Implementation is quite
complex.

- **SLR**:  Only marginally less limited than operator-precedence.  Otherwise,
the same advantages and disadvantages as LR(k) hold.

- **LALR(k)**:  Almost as powerful as LR(k+1).  Generating error messages is
somewhat more difficult than with LR(k).  Otherwise, the same advantages and
disadvantages as LR(k) hold.

- **LR(k)**:  This is the most powerful widely-known algorithm for which
ambiguities can be detected by inspecting the grammar.  Extending the grammar
requires intimate knowledge of the parsing algorithm; otherwise, you'll be
unable to interpret the "shift-reduce" and "reduce-reduce" conflict error
messages.  Generating useful error messages is moderately difficult.
Implementation is complex.

- **Earley**:  Can handle arbitrary context-free grammars. The downside is
that there is no way to check whether a grammar is ambiguous. However, the
algorithm will detect if a given input is ambiguous.  Extending the grammar is
trivial, checking it for ambiguity requires an arsenal of techniques (in
practice, most teams just hope that there is no problem there and tweak the
grammar until practical usage does not throw ambiguity errors anymore).  I
don't know how hard generating useful error messages is. I suspect it's hard
or impossible, but I'd have to ask a search engine to verify that.
Implementation complexity is almost as complex as LR(k) (the parsing algorithm
is more complex but you do not need to preprocess the grammar).  The algorithm
is worst-case polynomial in input length: quadratic if the input is
unambiguous, cubic if it is ambiguous. This is not a serious issue for small
inputs. There are variants that have better worst-case complexities, but these
are more complex.
