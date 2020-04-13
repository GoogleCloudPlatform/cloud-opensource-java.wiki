Object Oriented programming is more than using classes as structs to decompose an algorithm. Indeed object oriented programs do not model algorithms. They model entities in the problem domain. Algorithms and data structures are implementation details that can be changed without affecting the public surface. If an API exposes a particular algorithm, then the model is incomplete.

In the linkage checker and enforcer rule, we model a Java classpath. More specifically, these are the entities in play:

* Classpaths
* Classpath entries
* Jar files
* .class files
* Maven artifacts
* Maven dependencies
* Maven dependency graph

There are a few things that might be added. For example, it's easy to imagine a classpath entry that has a directory of compiled .class files rather than a jar file, though as yet we haven't needed that. But this is the basic list.
