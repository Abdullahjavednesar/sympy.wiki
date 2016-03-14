##Personal Information
Name: Zheng Luo/Vic Luo

Github username: htfy96

University: Shanghai Jiaotong University

Email: vicluo96@gmail.com

Timezone: GMT +8

Github: htfy96

I am a second-year university student majoring in Computer Science. The first line of my code was written in 2009. and I have spent lots of time on algorithms and coding since then. Now I work in a school laboratory that focuses on paper citation/coauthor network.

##Programming
###Platform and Editor
In most cases I work in Arch Linux and Vim is my second-to-none choice when writing C\+\+ programs, because C++ don't have very long method names or well-structured syntax like Java, therefore IDEs could only play a limited role in assisting coding. But I have to admit that when refactoring code, IDEs, such as CLion, tend to be more powerful than Vim+Plugins, while Vim wins in its keybindings and simplicity.

###Experience
From 2009 to 2013, I took part in various programming competitions using Pascal, and ranked 18th in my province among 200+ competitors.
Then, in 2014, I switched to C++/Python and implemented several programs:
 - `https://github.com/htfy96/network_algo` C++ network computation framework, possibly related to this project(will be discussed later)
 - `https://github.com/htfy96/htscheme` A tiny Scheme interpreter written in C++
 - `https://github.com/htfy96/nanoSearcher` A simple search engine based on PyLucene

My favorite features of Python is its explicitness - unlike Ruby whose philosophy is *there are a lot of ways to do one thing*, Python stands for *there is only one way to do things like this*, which is quite suitable for a scientific computation framework.

I have used `git` for around two years and got quite familiar with version management as well as resolving conflicts.

##Project Proposal

Although there is `NetworkX` package providing graph-related functions in Python, it cannot be used in a relatively large-scale graph, therefore I want to implement a fast, extensible graph module for `SymEngine`, which could process a `~10G` graph.

![Design Diagram](https://ooo.0o0.ooo/2016/03/14/56e6836c6a01c.png)
###Why Symengine
 - Graph is often involved with large number of nodes and edges, therefore we need better control of memory and instructions to improve  performace, and C++ is the best tool for such task.
 - There is already `networkX` which provides a tool for small-scale graph analysis (written in pure Python). We shouldn't reinvent the wheel.

###The initiative
My laboratory focuses on paper citation network, which often contains billions of nodes and edges. We often need to apply a certain algorithm to our citation network. However, current graph algorithm frameworks have some drawbacks:
 - Memory-only storage(e.g. SNAP): We don't have large enough memory to load the graph
 - Language: Most are based on Java/C#/Python, which cannot satisfy the need of speed
 - Client - Server architecture(e.g Neo4j as database): graph algorithm often require small random access, and the communication process costs much time
 - Database-dependent(e.g. SNAP): The algorithm of graph is highly dependent on the interface of database, I want to make a database-independent algorithm library, which is shown as above.

Therefore, I decide to implement a fast, extensible graph framework, and lots of work have been done in my `network_algo` repository since January.

The design of this library is explained as the diagram above. Current version stores graph in `Leveldb`, but the database could be replaced with a pure-memory storage for simplicity in SymEngine.

###Qualification
I worked on network analysis for around one year in my labotory, and previous algorithm contests also gained my knowledge on graph theory. I have studied various graph framework in the previous months, and have designed the prototype of such framework(`network_algo`).

###Previous work
There are already quite a few graph algorithm library, which often suffer from the problems mentioned above. But they might be helpful in implementing graph algorithms because 

###Schedule
My summer vacation is from Jun 20th to Sep 10th. I'm going to stay at school and work 40h/week during that time. Before that about 5~10 hours/week could be spent on this project.

Here is my schedule:

 |Period|Work|
 |:----:|:--:|
 |Before June 20th| Read `SymEngine`'s code, develop`network_algo`|
 | June 20th to July 15th | Try to integrate `network_algo` as a submodule of `SymEngine` and test |
 | July 15th to August 15th | Read books/papers. Implement common algorithms |
 | August 15th to August 30th | Implement some relatively more complex algorithm |
 | September 1st to September 10th | Test and bug fix |

###Contribution
I reviewed some code in SymEngine and opened https://github.com/symengine/symengine/issues/839 to give some suggestions on code quality. 

https://github.com/symengine/symengine/pull/844 , which includes some refactorization, was merged into the repository.