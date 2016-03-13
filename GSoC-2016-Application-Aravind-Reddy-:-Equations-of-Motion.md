                                                       

# ABOUT ME 
## UserName and Contact Information:   

Name                          :     Aravind Reddy Ayuluri  
University                    :     International Institute of Information Technology  
Email                         :     aravindreddy255@gmail.com  
IRC handle                    :     kanna at freenode.net  
Github user name              :     aravindkanna  

## Personal Background:
 I am Aravind Reddy Ayuluri, a third year undergraduate student at IIIT-Hyderabad. I am pursuing my degree in Computer Science Engineering. Currently I am working on Ubuntu 15.10 but by the time of start of program I will shift to Ubuntu 16.04 LTS. I use Sublime Text-2 as my primary editor to work as it is flexible to use on any OS with same features and yeah it has some nice features like Multiple Selections. I am proficient in C++ and Python. I like Python because it takes less time to develop though slower than C++. I made a Mini-Sql-Engine using Python which queries database and displays the output in standard format used by SQL. I made two games as well in Python. 

# CONTRIBUTIONS TO SYMPY

I started contribution to sympy from February-2016. I have listed below all the merged and unmerged contributions in the order latest first.

## Pull Requests
**[unmerged]** : [#10815](https://github.com/sympy/sympy/pull/10815). Previously there is no rebuild of a matrix from an Empty Matrix. This fix can do it successfully. Also it is a fix to the issue [#10770](https://github.com/sympy/sympy/issues/10770).

**[unmerged]** : [#10812](https://github.com/sympy/sympy/pull/10812). Previously berkowitz() function used to return an IndexError for Empty Matrix. Now it will return a tuple (1,).

**[unmerged]** : [#10786](https://github.com/sympy/sympy/pull/10786). This fix modifies functions like berkowitz_eigenvals(), berkowitz_eigenvects() and berkowitz_minors(). Previously they used to raise an error when applied for an Empty Matrix. Now they will return an empty dictionary, an empty list and an empty tuple respectively. 

**[merged]** : [#10783](https://github.com/sympy/sympy/pull/10783). This fix modifies the function condition_number(). It returns a rational number formed with numerator and denominator as maximum and minimum values respectively of the tuple which is returned when function singular_values() is called. For an empty matrix singular_values() returns an empty tuple. So this raises the error. But by standard norms this should return 1 for an empty matrix. The issue [#10782](https://github.com/sympy/sympy/issues/10782)  is solved as part of this fix. 

**[closed]** : [#10772](https://github.com/sympy/sympy/pull/10772). This is a fix for issue [#10719](https://github.com/sympy/sympy/issues/10719). But there is another pull request for the same issue which unfortunately I didn’t find. So closed the request.

**[closed]** : [#10767](https://github.com/sympy/sympy/pull/10767). I thought there should be a property for matrix to check whether it is empty or not. So I added a properrt `is_empty()` for Matrices module. But after a clear discussion with the experienced I came to learn that it would be redundant to have such property when there is `If container:` way to check whether a container is empty or not. So this request is closed.


##Issues Reported
**[open]** : [#10785](https://github.com/sympy/sympy/issues/10785). This is an issue which I found as part of my contribution of cleaning the sympy codebase. 

**[closed]** : [#10782](https://github.com/sympy/sympy/issues/10782). This is the issue which I found and also resolved.

**[open]** : [#10770](https://github.com/sympy/sympy/issues/10770). Matrices can be transformed to an empty matrix but they can't be rebuild again back to a matrix of real shape(which I mean to a non empty matrix) with the existing methods.

**[closed]** : [#10768](https://github.com/sympy/sympy/issues/10768). `singular_values()` function is returning IndexError when applied for empty matrices. Later this issue was solved when the issue [10719](https://github.com/sympy/sympy/issues/10719) was fixed.

#About Project

I liked Sympy because of its idea of providing better libraries so as to make it easy to compute many mathematical and physical expressions. 

TODO

## Problem Statement 
Understanding of the problem
## Motivation
Why this?


