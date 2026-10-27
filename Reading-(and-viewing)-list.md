This is a continually updated listing of relevant and interesting documents (and, where possible, links) for further reading:

### Graphs, Program representation

* [C2, The JIT In HotSpot](https://assets.ctfassets.net/oxjq45e8ilak/12JQgkvXnnXcPoAGoxB6le/5481932e755600401d607e20345d81d4/100752_1543361625_Cliff_Click_The_Sea_of_Nodes_and_the_HotSpot_JIT.pdf) by Cliff Click (:tv: [here is a video](https://www.youtube.com/watch?v=9epgZ-e6DUU))
* [A Simple Graph-Based Intermediate Representation](http://paperhub.s3.amazonaws.com/24842c95fb1bc5d7c5da2ec735e106f0.pdf) by Cliff Click, Michael Paleczny
* [CT IR Graph and Nodes](https://wiki.openjdk.java.net/display/HotSpot/C2+IR+Graph+and+Nodes) (OpenJDK wiki page)
* Too Much Theory by Cliff Click:
    * [Part 1](http://cliffc.org/blog/2012/02/12/too-much-theory/)
    * [Part 2](http://cliffc.org/blog/2012/02/27/too-much-theory-part-2/)
    * [Part 3](http://cliffc.org/blog/2012/03/24/too-much-theory-part-3/)
* [No More Gotos: ...](https://net.cs.uni-bonn.de/fileadmin/ag/martini/Staff/yakdan/dream_ndss2015.pdf) by Khaled Yakdan, Sebastian Eschweiler, Elmar Gerhards-Padilla, Matthew Smith
* [A Fast Algorithm for Finding Dominators in a Flowgraph](https://www.cc.gatech.edu/~harrold/6340/cs6340_fall2009/Readings/lengauer91jul.pdf) by Thomas Lengauer and Robert Endre Tarjan (here's [another link](https://www.cs.princeton.edu/courses/archive/fall03/cs528/handouts/a%20fast%20algorithm%20for%20finding.pdf))
* [A Simple, Fast Dominance Algorithm](https://www.cs.tufts.edu/~nr/cs257/archive/keith-cooper/dom14.pdf) by Keith D. Cooper, Timothy J. Harvey, and Ken Kennedy
* [SSA-based reduction of operator strength](https://scholarship.rice.edu/bitstream/handle/1911/13912/1360124.PDF) Christopher Allen Vick (pages 11-15, "Find Loops", is specifically of interest)
* [Testing Flow Graph Reducibility](https://core.ac.uk/download/pdf/82032035.pdf) by Robert Endre Tarjan
* [Combining Analyses, Combining Optimizations](https://scholarship.rice.edu/bitstream/handle/1911/16807/9610626.PDF?sequence=1&isAllowed=y) by Cliff Click (not OCR'd)
* [Copy-and-Patch Compilation](https://arxiv.org/pdf/2011.13127.pdf) by Haoran Xu, Fredrik Kjolstad
* [Computing Liveness Sets for SSA-Form Programs](https://hal.inria.fr/inria-00558509v2/document) by Florian Brandner, Benoit Boissinot, Alain Darte, Benoît Dupont de Dinechin, Fabrice Rastello
* [An Improvement to Bottom-up Tree Pattern Matching](https://dl.acm.org/doi/pdf/10.1145/41625.41640) by David R. Chase
* [Beyond Relooper: recursive translation of unstructured control flow to structured control flow](https://dl.acm.org/doi/abs/10.1145/3547621) by Norman Ramsey and related project [Waffle](https://github.com/cfallin/waffle) by Chris Fallin
* [Register Allocation for Programs in SSA Form](https://publikationen.bibliothek.kit.edu/1000007166/6532) by Sebastian Hack
* [SSA Elimination After Register Allocation](http://compilers.cs.ucla.edu/fernando/publications/papers/CC09.pdf) by Fernando Magno Quintão Pereira, Jens Palsberg

### JVM

* [The JVM Specification (version 17)](https://docs.oracle.com/javase/specs/jvms/se17/html/index.html)
* [The Moxie JVM Experience](https://www.semanticscholar.org/paper/TR-CS-0801-The-Moxie-JVM-Experience-Blackburn-Salishev/eeb2c5fe7becb2f385a1674e0a096f41f3fb2698?p2df) by S. Blackburn, Sergey I. Salishev, M. Danilov, Oleg A. Mokhovikov, Anton A. Nashatyrev, P. Novodvorsky, Vadim I. Bogdanov, X. Li, D. Ushakov
* [Confinement in the VM](http://cr.openjdk.java.net/~jrose/pres/201707-Confinement.pdf) by John Rose
* [Fast Interprocedural Class Analysis](https://www.cs.cornell.edu/courses/cs711/2005fa/papers/dcg-popl98.pdf) by Greg DeFouw, David Grove, Craig Chambers
* [Space- and Time-Efficient Implementation of the Java Object Model](https://researcher.watson.ibm.com/researcher/files/us-bacon/Bacon02Space.pdf) by David F. Bacon, Stephen J. Fink, and David Grove

### Types and dispatch

* [Efficient implementation of Java interfaces: Invokeinterface considered harmless](https://dl.acm.org/doi/pdf/10.1145/504311.504291) by Bowen Alpern, Anthony Cocchi, Stephen Fink, David Grove (paywall)
* [Fast Static Analysis of C++ Virtual Function Calls](https://courses.cs.washington.edu/courses/cse501/04wi/papers/bacon-oopsla96.pdf) by David F. Bacon and Peter F. Sweeney (describes RTA in section 2.3) (here's [another link](https://www.cs.cornell.edu/courses/cs711/2005fa/papers/bs-oopsla96.pdf))
* [Perfect Hashing as an Almost Perfect Subtype Test](https://www.researchgate.net/publication/220404368_Perfect_Hashing_as_an_Almost_Perfect_Subtype_Test) by Roland Docournau
* [Practical virtual method call resolution for Java](https://www.researchgate.net/publication/221321553_Practical_virtual_method_call_resolution_for_Java) by Vijay Sundaresan, Laurie J. Hendren, Chrislain Razafimahefa, Raja Vallée-Rai, Patrick Lam, Etienne Gagnon, Charles Godin

### LLVM

* [The LLVM language reference](https://llvm.org/docs/LangRef.html)
* [The LLVM `getelementptr` instruction](https://llvm.org/docs/GetElementPtr.html)
* [A Complete Guide to LLVM for Programming Language Creators](https://mukulrathi.co.uk/create-your-own-programming-language/llvm-ir-cpp-api-tutorial/) by Mukul Rathi
* [Mapping High Level Constructs to LLVM IR](https://mapping-high-level-constructs-to-llvm-ir.readthedocs.io/en/latest/README.html) by [Various authors](https://github.com/f0rki/mapping-high-level-constructs-to-llvm-ir/graphs/contributors)
* [How to learn compilers: LLVM edition](https://lowlevelbits.org/how-to-learn-compilers-llvm-edition)
* [Opaque pointers](https://llvm.org/docs/OpaquePointers.html)

### Memory models

* [Java Memory Model Pragmatics](https://shipilev.net/blog/2014/jmm-pragmatics/) by Aleksey Shipilëv
* [Using JDK 9 Memory Order Modes](http://gee.cs.oswego.edu/dl/html/j9mm.html) by Doug Lea
* [P0098R0: Towards Implementation and Use of memory order consume](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0098r0.pdf) by Paul E. McKenney, Torvald Riegel, Jeff Preshing, Hans Boehm, Clark Nelson, Olivier Giroux, and Lawrence Crowl, among others

### Libraries

* [Eclipse OMR](https://github.com/eclipse/omr), with some useful/interesting GC implementations
* [Jarmin](https://github.com/eclipse/openj9-utils/tree/master/jarmin), a closed-world DCE tool for Java
* An [interesting article](https://rethinkdb.com/blog/making-coroutines-fast/) about coroutines using `swapcontext(3)`
* :tv: [C++ Exceptions and Stack Unwinding](https://www.youtube.com/watch?v=_Ivd3qzgT7U) by Dave Watson at CppCon 2017

### Locks & synchronization

* [Implementing Fast Java™ Monitors and Relaxed-Locks](https://www.usenix.org/legacy/event/jvm01/full_papers/dice/dice.pdf) by David Dice
* [Thin Locks: Featherweight Synchronization for Java](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.90.664&rep=rep1&type=pdf) by David F. Bacon, Ravi Konuru, Chet Murthy, Mauricio Serrano
* [Compact Java Monitors](https://arxiv.org/pdf/2102.04188.pdf) by Dave Dice, Alex Kogan

### CPU-specific

* [A Tutorial Introduction to the ARM and POWER Relaxed Memory Models](https://www.cl.cam.ac.uk/~pes20/ppc-supplemental/test7.pdf) by Luc Maranget, Susmit Sarkar, Peter Sewell
* [Specifying ARM Concurrency: Multicopy-Atomic Axiomatic and Operational Models for ARMv8](https://www.cl.cam.ac.uk/~pes20/armv8-mca/armv8-mca-draft.pdf) by Christopher Pulte, Shaked Flur, Will Deacon, Jon French, Susmit Sarkar, Peter Sewell

### Escape analysis

* :tv: [Falcon JIT and escape analysis](https://www.youtube.com/watch?v=WHiU2-h_kRM) (video) by Artur Pitipenko
* [Partial Escape Analysis and Scalar Replacement for Java](https://ssw.jku.at/Teaching/PhDTheses/Stadler/Thesis_Stadler_14.pdf) by Lukas Stadler
* :tv: [Current state of [escape analysis] and its uses in the JVM](https://www.youtube.com/watch?v=p1MhRBYS-k0) (video) by Charlie Gracie
* [Escape analysis for Java](https://dl.acm.org/doi/10.1145/320385.320386) by Jong-Deok Choi, Manish Gupta, Mauricio Serrano, Vugranam C. Sreedhar, Sam Midkiff
  * [Stack Allocation and Synchronization Optimizations for Java Using Escape Analysis](https://dominoweb.draco.res.ibm.com/reports/rc22340.pdf) by Jong-Deok Choi, Manish Gupta, Mauricio Serrano, Vugranam C. Sreedhar, Samuel Midkiff (**NOTE:** This is a longer version of the _"Escape analysis for Java"_ paper)
* [Gist: HotSpot Escape Analysis and Scalar Replacement Status](https://gist.github.com/JohnTortugo/c2607821202634a6509ec3c321ebf370)
  * [Escape Analysis in the Context of Dynamic Compilation and Deoptimization](https://www.usenix.org/legacy/events/vee05/full_papers/p111-kotzmann.pdf) by Thomas Kotzmann, Hanspeter Mössenböck - According to the gist, C2's interprocedural analysis is currently based on this paper.

### Other

* [Scalable Propagation-Based Call Graph Construction Algorithms](http://web.cs.ucla.edu/~palsberg/tba/papers/tip-palsberg-oopsla00.ps) by Frank Tip, Jens Palberg
* :tv: [The Coffee Compiler Club](https://www.youtube.com/channel/UCbutMk6cKrH8q4sJyQHGPVQ) (ongoing video series) by Cliff Click and various others
* [Initialize Once, Start Fast: Application Initialization at Build Time](http://www.christianwimmer.at/Publications/Wimmer19a/Wimmer19a.pdf) by Christian Wimmer, Codrut Stancu, Peter Hofer, Vojin Jovanovic, Paul Wögerer, Peter B. Kessler, Oleg Pliss, Thomas Würthinger
* [GraalVM Publications](https://www.graalvm.org/community/publications/) by various authors
* [An Optimization-Driven Incremental Inline Substitution Algorithm for Just-in-Time Compilers](http://aleksandar-prokopec.com/resources/docs/prio-inliner-final.pdf) by Aleksandar Prokopec, Gilles Duboscq, David Leopoldseder, and Thomas Würthinger
