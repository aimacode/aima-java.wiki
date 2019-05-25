# About the design of the CSP package

A Constraint Satisfaction Problem ([CSP](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/csp/CSP.java)) consists of [Variables](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/csp/Variable.java), corresponding [Domains](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/csp/Domain.java), and [Constraints](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/csp/Constraint.java) imposing restrictions to legal combinations of values. A solution is an [Assignment](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/csp/Assignment.java), which satisfies all constraints.

The following UML class diagram gives an overview of the AIMA3e CSP implementation:

![Class Diagram CSP package](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/uml/CspPackage-CD.png)

Most classes and interfaces are generic. They use type parameters for the types to represent variables
`VAR` and values `VAL`. `VAR` must be bound to a subclass of [Variable](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/csp/Variable.java) to make sure that all variables have a name.

See [MapColoringCspDemo](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-gui/src/main/java/aima/gui/demo/search/MapColoringCspDemo.java) to see how to plug all elements together.
