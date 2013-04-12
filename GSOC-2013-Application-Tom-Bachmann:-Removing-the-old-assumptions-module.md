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

In early 2012, I started the "agca" ("algebraic geometry and commutative algebra") module for sympy. It aims to leverage the low-level groebner basis algorithms and package them into nice first-class objects, so as to create a system for computations in commutative algebra, similar to singular or macaulay.

In summer 2012, I participated again in GSOC, this time as a mentor for the [[category theory module|GSoC 2012 Report Sergiu Ivanov: Category Theory Module]]. In parallel to that, I did a three month internship at Google Switzerland, working on google calendar (I was doing backend work, mostly in java).

Naturally, I have quite a lot of experience with both python and git. (I am also experienced in C and C++, java, and x86-64 assembler.) I do my coding on my x86-64 laptop, running debian (testing). My editor of choice is vim (several years ago I decided to learn either vim or emacs, for some reason I tried vim, and stuck with it). One thing I like about python is that it allows a programmer to turn ideas into code rather directly, as in for example statements like `if all(x > 4 for x in L if x.is_Integer)`. The most advanced python language/library feature I remember using (off the top of my head) are custom decorators.

### Patch requirement

Large bodies of my code are in master, so I obviously have a lot of merged pull requests. See [[here|https://github.com/sympy/sympy/pulls/ness01?direction=desc&page=1&sort=created&state=closed]].

# Project

A core part of any CAS is the *assumptions system*. This is the subsystem used to record and infer properties of expressions. For example, the expression \(abs(x)\) can be simplified to \(x\), provided \(x\) is known to be non-negative real number. As another example, the equation \(ax + b = 4\) has precisely one solution, *provided \(a\) is a non-zero element of a field*. This is the "recording" of assumptions part of any assumptions system. The other is *inference*. For example, if \(x\) is a real number, then \(x**2 + 1\) is always a positive number. If the user has specified the first property ("\(x\) is real"), then the CAS should be able to figure out the second property ("\(x**2 + 1\) is positive") on its own.

These examples make it clear that the assumptions system is an incredibly central part of the CAS, since virtually any algorithm will only work under some restrictions. It follows that significant changes to the assumptions system are, in all likelyhood, very very hard to implement. Sympy indeed has an assumptions system, in fact two. There is the "old" assumptions system, and a "new" assumptions system. The aim of this project is to remove the old one.

Since it was claimed above that significant changes to the assumptions system are very difficult to do, and replacing the entire system certainly counts as a significant change, we should naturally question the necessity of it. The main issues with the current assumptions system can be summarized as follows:

1. it is of limited expressiveness
2. it is very hard to extend
3. it is esoteric and under-documented
4. it is *very* tightly coupled to the core
5. it incurs significant performance overhead

These issues are interrelated, and I will explain them to some extent. It is important to recall the history of the current assumptions system: sympy has naturally *always* needed such a system, and basically the current system is the organic outgrowth of years of development (as far as I know). This explains the first four points. I have only cursory knowledge of the last issue mentioned above (performance impact). As far as I know, the story goes roughly like this: since the assumptions system is so tightly coupled to the core, (a) radical restructurings of the core for performance improvement are essentially impossible, and (b) in the bulk creation of "dumb" objects, setup of the assumptions becomes the dominant source of delay.

It is also important to keep in mind the strong suits of the old system: the current system is well-tested, easy to use, and highly optimized. It is also very resilient: the inference engine works in such a way that inference rules can be scattered all throughout sympy (typically near the types of objects they are about), can call each other recursively in any desired way, and still there will never be an infinite loop, and the derived conclusions are always consistent.

Any new system will have to be at least as good as this. Additionally, it has to address a significant subset of (1) to (5), in order to merit the large effort required to replace the old system. This is a formidable task indeed, which has been ongoing for four years now. It started (as far as I know) in 2009, with a GSOC [[project on assumptions|GSoC 2009 Assumptions Report]]. This project aimed to address issues (1) and (2). It was largely successful in doing so: the project created a highly expressive and very powerful new assumptions system. Replacing the old system by the new one was unseccessful though, largely for performance reasons. In 2010 then, naturally, there was a GSOC [[project|GSoC 2010 Supercharging Assumptions Report]] to improve the new assumptions system, and replace the old one. Vast improvements were implemented to the core algorithms underlying the new assumptions system (i.e. the SAT solver). However, replacing the old system still did not work out. The attempt hit a variety of practical problems, including caching, uncovering bugs, incompatibilities with the old system, and performance issues.

Since then, few people have dared touch the old system significantly, and little work has been done on the non-integrated old system (understandably). However, anyone who has ever written any amount of code for sympy has interacted with the assumptions system, and almost everyone has stumbled across problems related to the issues above.

The same is true for me, and I want to remedy the problem. I am in the fairly unique position of being both an experienced sympy developer, and having a lot of free time over the summer. I want to use this GSOC project to fund my working full-time on finally getting rid of the old assumptions system.

# Deliverables

The main aim of this project is deceptively modest: replace the usage of the old assumptions sytem by the new system, remove the old system, and do not negatively impact performance or functionality in doing so. (Of course, as discussed above, this will also have a large *positive* impact throughout sympy.)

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

The new assumptions system differs from the old one quite drastically. In particular:

- assumptions are stored differently
- assumptions are represented differently
- relations are represented differently
- they use completely different inference methods.

Most of these differences are by design, and are what makes the new system more powerful.

The new assumptions system has the following conceptual and practical shortcomings over the old system:

- consistency of inferred facts is not ensured
- relies global state, so is not side-effect free
- cannot express \(symbol('x', positive=True)\) without appending to global state
- scales linearly with global state

To understand the first point, one has to observe that the new system uses two quite different ways of resolving queries: TODO

# Tentative schedule