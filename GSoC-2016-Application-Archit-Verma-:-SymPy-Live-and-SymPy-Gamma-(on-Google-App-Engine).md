## Table of contents

* [Basic Information](#basic-information)
  * [Personal Details](#personal-details)
  * [Personal Background](#personal-background)
* [Programming Details](#programming-details)
  * [Platform and Editor](#platform-and-editor)
* [Contributions to SymPy](#contributions-to-sympy)
* [The Project](#the-project)
  * [Brief Overview](#brief-overview)
  * [The Plan](#the-plan)
* [Timeline](#timeline)
* [References](#references)

## Basic Information

### Personal Details
**Name**: Archit Verma

**Email**: architv07@gmail.com

**University**: [Delhi Technological University, India](http://dce.edu)

**Github/IRC**: [architv](https://github.com/architv)

**Blog**: [architv.me](http://architv.me) 

**Timezone** :  IST (UTC +5:30)

### Personal Background
I am a 4th year undergraduate pursuing Bachelor of Technology in **Electronics and Communication** Engineering at Delhi Technological University, India. I have a keen interest in Electronics and Computer Science. I have taken various relevant courses during my undergraduation including Advanced Engineering Mathematics - I,II, Discrete Mathematics, Introduction to Data Structures, Algorithm Design and Analysis and Web Technologies.

## Programming Details

### Platform and Editor
I work on an **Ubuntu 14.04 LTS** machine and have **Sublime Text 3** as my primary text editor because of its light-weightedness compared to an IDE and the great add-ons it has. I also sometimes use VIM.

### Programming Experience
I have been programming for close to three years now. I mostly use Python and JavaScript for most of my projects. I am also familiar with Java and PHP. I have worked on various projects on the web, most of which are open source.

* **[Soccer CLI](https://github.com/soccer-cli)**: A command line app to get all football scores.
* **[Challenge Hunt](https://github.com/ChallengeHunt/challengehunt)**: An app that lists coding contests and hackathons from around the world.
* **[Harvey](https://github.com/soccer-harvey)**: A command line app to manage license for open source projects.
* **[StalkCoder](bit.ly/stlkcdr)**: A chrome plugin to compare your rank on popular sport programming website codechef.

### Python Experience
I have been using Python for two years. I like python over other languages for it's english like syntax, small learning curve and the fact that it makes prototyping extremely fast. My favorite feature in Python is map, filter and reduce. Using them with lambda makes working with lists super easy.

I am very much familiar with  version control system git and have been using it(GitHub, Bit Bucket) to contribute to open source projects.
 
## Contributions to SymPy
I first came accross SymPy in around mid January this year and have contributed to SymPy since then.
* **(Merged)** [PR #10443](https://github.com/sympy/sympy/pull/10443) : `Dict: Added support for collections.defaultdict`
Added support for `collections.defaultdict` which was previously not available.

* **(Open)** [PR #10517](https://github.com/sympy/sympy/pull/10517) : `zeta function: zeta(x) for Re(x-1) not zero is finite`

### Bugs/issues reported:

# The Project

## Brief Overview

I plan to work on SymPy gamma. SymPy is a very useful library and is used in the backend of many other CAS systems like Mathics and Sage. Also, it's a great open source alternative to Maple, Mathematica and Matlab.

Currently Wolfram Alpha has a lot of powerful features but most of them are only available for a pro account(paid account). Having a free and open source alternative with SymPy, would be very useful for anyone looking for an alternative CAS system.

## The Plan

I paln to broadly work on two features:

**Natural Language Parsing**: This is one of the most important features of sympy. SymPy Gamma parser does good job of understanding the basic queries but fails for natural inputs and text-based math like Wolfram Alpha. This issue has been brought up many times and I went through the mailing list which had some [informative discussions](https://groups.google.com/forum/#!searchin/sympy/parser/sympy/ANSRbwQ40eE/ZL22a5r6O1sJ) regarding this. I also went through the [parsing wiki page](https://github.com/sympy/sympy/wiki/Parsing) and a [research paper regarding this](http://www.cs.berkeley.edu/~fateman/papers/ambigmath.pdf). I understand that this is a complex problem but I have some experience with Natural Language Processing which would help me in bringing up a solution.


**Full-length symbol keyboard**: Currently SymPy only supports a basic keyboard with seven symbols. Since SymPy Gamma is an end user application it makes a lot of sense to have a full fledged symbol keyboard. Also, having a symbol keyboard would also be very beneficial for people using SymPy Gamma on mobile phones. 


## Timeline
**TODO**

#### Community Bonding Period & Week 1

#### Week 2

#### Week 3

#### Week 4

#### Week 5

#### Week 6

#### Week 7

#### Week 8

#### Week 9

#### Week 10

#### Week 11

#### Week 12

#### Week 13

# References
* [1] Mailing List Discussion: [https://groups.google.com/forum/#!searchin/sympy/parser/sympy/ANSRbwQ40eE/ZL22a5r6O1sJ](https://groups.google.com/forum/#!searchin/sympy/parser/sympy/ANSRbwQ40eE/ZL22a5r6O1sJ)
* [2] Research Paper(An Ambiguous Grammar for Mathematics): [http://www.cs.berkeley.edu/~fateman/papers/ambigmath.pdf](http://www.cs.berkeley.edu/~fateman/papers/ambigmath.pdf)
* [3] [Wolfram Alpha](http://www.wolframalpha.com/)