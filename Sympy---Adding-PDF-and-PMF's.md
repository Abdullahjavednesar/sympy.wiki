# The Idea

The ability to think probabilistically is a fundamental component of scientific literacy. Modelling uncertainty with PDF and PMF's (Probability Mass Functions and Probability Distribution Functions) can be quite useful in study of various parts of Physics (Quantum Mechanics specially). Many of the phenomenons which occur in Physics involve analysis of probabilistic distributions.

Analyzing such type of data can be truly useful in many ways and here sympy can prove to be very useful. Take for instance the distribution of a lifetime of a particle given by a certain function symbolically. We might want to infer many things from it. Let's say we might want to draw the cumulative distribution function, or distribution given a constraints, etc.

Here's some rough plan:

1. Implementing PDF's and PMF's which could give correspoinding P(x) and f(x) values.

2. Returning Marginal PDF's from joint distributions.

3. Making Derived Distributions.

4. Conditioning on PDF's and PMF's.

5. Enable plotting of PDF's and PMF's.
