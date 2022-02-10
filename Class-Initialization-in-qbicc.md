## Overview

One of the goals of the qbicc project is to explore technical approaches for adapting Java's specification of class initialization to fully support native image compilation.  Enabling build-time evaluation of complex class initialization logic is essential for obtaining much of the benefits of native image compilation: reduced memory footprint and fast startup.  However, both the core JDK and many frameworks will not be primarily be used in native image scenarios.  Therefore, it is essential that the approach taken for build-time initialization enables both the existing runtime class initialization and the new build-time class initialization logic to co-exist. Furthermore, for as many cases as possible, the class initialization code should be shared between the two usage scenarios and have non-surprising semantics in both.

## Build-time Initialization

In qbicc, all classes are initialized at build-time. Class initialization at build time is performed according to the existing semantics of Java class initialization driven by build-time execution of the `<clinit>` methods of reachable classes. The set of reachable classes is determined iteratively, starting with the program entrypoints and adding methods/classes they utilize until no further reachable classes are discovered (a fixed point is reached). 

After build-time initialization has completed, a build-time heap has been constructed that contains the objects that were created by the build-time execution of the `<clinit>` methods.  Using the reachable static fields of the reachable program as roots, this build-time heap is serialized into the native image.  This set of objects will form the initial runtime heap of the program when it is executed.

## Runtime Initializers

## Adjusting Heap Serialization

## Patching: Migration for Existing Classes

## Design Alternatives

A number of alternatives were considered before arriving at the final design documented here.  The technical discussions and options considered can be explored starting in https://github.com/qbicc/qbicc/discussions/764. 