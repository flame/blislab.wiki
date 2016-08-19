
Abstract
============

Matrix-matrix multiplication is a fundamental operation of great
importance to scientific computing and, increasingly, machine learning.
It is a simple enough concept to be introduced in a typical high school
algebra course yet in practice important enough that its implementation
on computers continues to be an active research topic. This note
describes a set of exercises that use this operation to illustrate how
high performance can be attained on modern CPUs with hierarchical
memories (multiple caches). It does so by building on the insights that
underly the BLAS-like Library Instantiation Softare (BLIS) framework by
exposing a simplified “sandbox” that mimics the implementation in BLIS.
As such, it also becomes a vehicle for the “crowd sourcing” of the
optimization of BLIS. We call this set of exercises “”[^1].

[^1]: https://github.com/flame/blislab



Introduction {#sec:introduction}
============

tro

Step 1: The Basics
==================

02step1

Step 2: Blocking
================

03step2

Step 3: Blocking for Multiple Levels of Cache
=============================================

04step3

Step 4: Parallelizing with OpenMP
=================================

05step4

Conclusion {#sec:conclusion}
==========

06conclusion

Useful links {#useful-links .unnumbered}
------------

07links

Acknowledgments {#acknowledgments .unnumbered}
---------------

We thank the other members of the Science of High-Performance Computing
(SHPC) team for their support. This research was partially sponsored by
the Nantional Science Foundation grant ACI-1148125/1340293 and Intel
through its funding of the SHPC group as an Intel Parallel Computing
Center.

<span>*Any opinions, findings and conclusions or recommendations
expressed in this material are those of the author(s) and do not
necessarily reflect the views of the National Science Foundation
(NSF).*</span>
