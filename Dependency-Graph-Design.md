## Definitions

Artifact

Dependency

Maven Coordinates

Project

Dependency Graph

Dependency Tree: there is no such thing. A Maven dependency graph is not a tree. It can and more often than not does contain cycles. 

Classpath: an ordered list of jar files, zip files, and directories, each of which contains Java class files. Maven-repository-based Build tools such as Maven, Gradle, and Ivy use different algorithms to convert a dependency graph into a classpath. That is, there is not a unique classpath for each dependency graph. javac and the Java virtual machine only read the classpath and do not consider the dependency graph. 

## Library Design (not yet implemented) 

This is how we model the above concepts.

Artifacts are represented by the Aether Artifact class.

Dependencies are represented by the Dependency class.

Dependency graphs are represented by the DependencyGraph class.

Instead of producing a pure classpath, we produce an annotated classpath. This is an ordered list of jar files, the same as Maven or Gradle would produce. However in our data structure each node in the list is annotated with its Maven coordinates and with a pointer to the corresponding Dependency node in the graph. 