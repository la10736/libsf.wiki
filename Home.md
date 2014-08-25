Now that is just log of what I'm doing... Maybe sometime I will explain the algorithms and how to use or extend it.

Ok, now I changed a little bit the target of the project. The original idea was a C library to computing the size function (one of the arguments of my PHD thesis) and a Python binding of that library (via Cython). Why python? First of all because ... I like python :) ... Ok there are lot good things to chose python but for me that are the mains:

* Python is simple
* Python is designed for experimenting
* Python support well both function programming and object orienting programming
* Python is simple to profile and optimize and Cython can give great results
* Python have a very good (from performance point of view) library for mathematics and numerical analysis like scipy e numpy... and for a lot of things it is like Matlab.... that is very comfortable for mathematicians :)
* Anything else?

I take my old code (15 years old code :) ) and write a library for linux system. My old teacher and his student ask me to do some changes to the result (including in the size function the maximum value of the measuring function). It was clear to me that the old code _cannot be changed as is_ without risk regressions and very hard debugging. So I start to write tests and experimenting _check_ library (I don't like it... but maybe I don't understand it very well).

I was done with the C stuffs... I had to stars with the python binding by Cython... But that is not portable because the library is not portable yet (I was using make file, automake, autoconf etc...). So I chose to write a _pure python_ version of the algorithms. 

The real goods of the python version is it could be more portable and very useful to understand what size functions and H0Tree are. The algorithms in python results straightforward and very simple to understand.

Now, 25 August 2014, the python version is complete and need just some optimization. I chose voluntary to write lazy and unoptimized code because I learned that the bottleneck frequently are not where we thing they are.... So the core part (Tarjan's union-find data structs) has a standard (and unoptimized) implementation because I want to reduce the optimization of the algorithm to chose a right implementation for that algorithm.

Now I must catch all bottlenecks that not concern the union-find and remove it before to concentrate on union-find algorithm.

That work will be documented in [Profiling Base Python Algorithm](Profiling Base Python Algorithm)