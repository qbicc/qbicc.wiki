## Overview

One of the goals of the qbicc project is to explore technical approaches for adapting Java's specification of class initialization to fully support native image compilation.  Enabling build-time evaluation of complex class initialization logic is essential for obtaining much of the benefits of native image compilation: reduced memory footprint and fast startup.  However, both the core JDK and many frameworks will not be primarily used in native image scenarios.  Therefore, it is essential that the approach taken for build-time initialization enable both the existing runtime class initialization and the new build-time class initialization logic to co-exist. Furthermore, for as many cases as possible, the class initialization code can be shared between the two usage scenarios and have non-surprising semantics in both. 


## Build-time Initialization

## Runtime Initializers

## Adjusting Heap Serialization

## Patching: Migration for Existing Classes

## Design Alternatives

A number of alternatives were considered before arriving at the final design documented here.  The technical discussions and options considered can be explored starting in https://github.com/qbicc/qbicc/discussions/764. 