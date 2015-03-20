## Table of contents

* [Basic Information](#basic-information)
* [Contributions to SymPy](#contributions-to-sympy)
* [The Project](#the-project)
* [Execution](#execution)
* [Timeline](#timeline)
* [Background Work and Programming Skills](#background-work-and-programming-skills)
* [Notes](#notes)
* [References](#references)

---

## Basic Information

**Name**: Sudhanshu Mishra<br/>
**Email**: mrsud94@gmail.com<br/>
**University**: BITS Pilani, India<br/>
**Gitter/IRC**: debugger22<br/>
**GitHub**: [debugger22](http://github.com/debugger22)<br/>
**Blog**: http://blog.sudhanshumishra.in<br/>

---

### Contributions to SymPy

I've created 53 pull requests out of which 41 have been merged. You can see all of them [here](https://github.com/sympy/sympy/pulls?q=is%3Apr+author%3Adebugger22+is%3Aclosed).

---

### The Project

This project aims to pick up the work started by [Aaron](https://github.com/asmeurer) of replacing old assumption system with the new one. Although this is a lot of work and might not complete in the summer, I'll be working on it as long as it takes to complete. Since it will change the API, I think it's good to ship it before 1.0.

I saw this project on ideas page and I find it necessary and challenging. I also have a lot of things for the headstart which have already been done by Aaron. For e.g. [#2508](https://github.com/sympy/sympy/pull/2508) and [#7925](https://github.com/sympy/sympy/pull/7925)

[Here's](https://groups.google.com/forum/#!topic/sympy/PHR136kdxc4) the link to the topic on mailing list.

**TODO**

---

### Execution

I'll start with making new assumptions read old assumptions.

For example:
```
>>> n = Symbol('n', integer=True)
>>> ask(Q.integer(n))
True
```

**TODO**

---

### Timeline

From my past experiences I can say that things can change in a very small period of time. For example, some bug comes up which has to be fixed before anything more can be done. However, I'll propose a tentative timeline for this one too after discussing the plan of execution with my mentor. This, at least, helps in keeping tab on how much you are lagging.


##### Community Bonding Period

As I'm already a SymPy developer I'll not waste time learning basic things about SymPy. I can use this time to start working on my project. The speed might be slow as I'll have exams during this period.

**TODO**

---

### Background Work and Programming Skills

I am a third year undergraduate student of Information Systems at BITS Pilani, India. I've been contributing to SymPy for over an year and was accepted as a student in GSoC'14. The basic version of my project was shipped in the latest release. It's not fully complete though. I'll try to improve it in future.

I use Ubuntu in general. I keep switching the desktop environment for mixed reasons. I've also used FreeBSD and CentOS as servers. I use Sublime Text for development and vim/nano for SSH sessions. I'm also well versed with IntelliJ IDEA as I've been working on Android apps for quite some time.

I've done basic engineering courses on Mathematics. Few more courses that are best suited for the project:

    * Logic in Computer Science
    * Data Structures and Algorithms
    * Principles of Programming Language
    * Discrete Mathematics in Computer Science
    * Software Engineering
    * Software Testing.

Other than these I've also done courses like Operating systems, compilers, etc.

I'll be devoting my full time during the summer. As of now I've nothing planned for the summer.

Following are some of the open source projects that I created using Python:
* [BinPy](https://github.com/BinPy/BinPy) For electronics computation and simulation. It is a library to provide a base to develop circuit based applications and educational software on top of it. We were a mentoring organization under the umbrella of PSF in GSoC'14 which was mentored by my college seniors.

* [Jarvis](https://github.com/IEEE-BITSG/Jarvis) A small attempt to clone Jarvis like system using Google's STT and TTS. *It doesn't work now because Google deprecated its free speech engine. :(*

* [Sentiment Analyzer](https://github.com/debugger22/sentiment-analyzer) A sentiment analyzer especially for tweets.

I've also deployed two Android apps on Google Play which I created with my friends.

* [Lenx](http://www.lenxapp.com) It simulates long exposure photography on Android. It uses OpenCV for that purpose. We've also used Google's RenderScript and C++ to boost performance.

* [Potential](https://play.google.com/store/apps/details?id=com.paranoidgems.potential) It's a web based application which syncs battery, wifi and bluetooth across all your devices. We've used Java for Android and JavaScript for backend.

Some of my other projects that I did for my courses can be seen [here](https://github.com/debugger22?tab=repositories).

Python has very shallow learning curve. I like it mainly because it is an interpreted language which gives you freedom to do so much things dynamically. Prototyping anything in Python is very easy and requires less man-work than any other programming language. I've used IPython notebooks to give lectures while teaching Python to fellow students in my college. Since I started programming as a web developer, I used `django` all the time which made me familiar with Python in the beginning.

I like `itertools` because of its magical functions which are written to handle iteration based algorithms. They are fast and use memory efficiently.

From a developer point of view I love the object oriented hierarchy of SymPy. This really helps the developers in extending SymPy. As a user I like the feature which shows steps of integration on sympy gamma.

I've been using git and GitHub for more than two years and I think that I've mastered the basics.

---


### Notes

* I have no commitment during summer which means I'm free to work completely on my project.

* I am enthusiastic about seeing my work getting used by people. If by any chance my work doesn't get merged in the master by the end of the summer, I would work towards merging it beyond the summer.

---

### References

* A plan for the assumptions https://groups.google.com/forum/#!searchin/sympy/assumptions/sympy/wlXB4jngnW0/8G5QNz3Kf0EJ
* Migrate from old assumptions to new assumptions https://github.com/sympy/sympy/issues/6730
* Assumptions handlers https://github.com/sympy/sympy/wiki/assumptions_handlers
* Documenting new assumptions https://github.com/sympy/sympy/pull/2538
* FOL https://github.com/sympy/sympy/pull/7608
* Contradictory facts about infinities in the new assumptions https://github.com/sympy/sympy/issues/5976