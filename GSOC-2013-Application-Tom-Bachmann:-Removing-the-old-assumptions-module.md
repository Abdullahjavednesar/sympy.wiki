This application is work in progress.

# Preliminaries

My name is Tom Bachmann and I study mathematics (fourth year) at Cambridge university, England. After the summer I will be doing a PhD with Fabien Morel in Munich, Germany.

email: tb401@NOSPAMcam.ac.uk (remove the NOSPAM)

alternate email: e_mc_h2@NOSPAMweb.de

IRC: ness (authenticated with freenode)

github: ness01

I am currently studying for my final exams. These will finish at the beginning of June. Until then, the amount of time I am able to invest is very limited. This is also why I am almost never online in IRC (but I am virtually always reachable by email). This will change once my exams are over.

Of course, if my proposal is accepted, I will be working full time (i.e. 40h/week) on the project.

### Personal background

I am about to finish my four year masters course at cambridge. My main interests are algebraic geometry and homological/homotopical algebra. After the summer I will be pursuing a PhD in the field of A^1-homotopy theory. Most of these topics are extremely theoretical (although commutative algebra also has an interesting computational side). Nonetheless I would like to assure the reader that I am both interested in and capable of very practical software development.

In 2011, I participated in GSOC for sympy for the first time. My [[proposal|GSoC 2011 Application Tom Bachmann: Definite Integration]] to implement an integration algorithm using Meijer G-functions was accepted and successful. Here is my [[report|GSoC 2011 Report Tom Bachmann: Definite Integration]]. All code is currently in master and working.

In 2012, I participated again in GSOC, this time as a mentor for the [[category theory module|GSoC 2012 Report Sergiu Ivanov: Category Theory Module]]. In parallel to that, I did a three month internship at Google Switzerland, working on google calendar (I was doing backend work, mostly in java).

Naturally, I have quite a lot of experience with both python and git. (I am also experienced in C and C++, java, and x86-64 assembler.) I do my coding on my x86-64 laptop, running debian (testing). My editor of choice is vim (several years ago I decided to learn either vim or emacs, for some reason I tried vim, and stuck with it). One thing I like about python is that it allows a programmer to turn ideas into code rather directly, as in for example statements like `if all(x > 4 for x in L if x.is_Integer)`. The most advanced python language/library feature I remember using (off the top of my head) are custom decorators.

### Patch requirement

Large bodies of my code are in master, so I obviously have a lot of merged pull requests. See [[here|https://github.com/sympy/sympy/pulls/ness01?direction=desc&page=1&sort=created&state=closed]].

# Project

# Deliverables

The main aim of this project is deceptively modest: replace the usage of the old assumptions sytem by the new system, remove the old system, and do not negatively impact performance or functionality in doing so. (Of course, as discussed above, this will also have a large *positive* impact.)

As discussed below, this is actually a highly nontrivial task, whose solution will require improvenents throughout sympy. These include:

- a redesigned caching system
- optimization of new assumptions code to remove linear complexity
- new features for the new assumptions code, to achieve backwards compatibility
- stop the new assumptions from deriving contradictory conclusions

There is a second core part to this project, which is to very carefully document the new assumptions system.

## Stretch goals

Hopefully it should be possible to make progress on at least one of these points:

### dynamically defined assumptions
### transforming the current autosimplification system of sympy into autorefinement
### improving refine() using logpy

# Discussion and plan

# Tentative schedule