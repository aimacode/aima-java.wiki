### Project Organization
__AIMA4e__ is organized into 4 modules:  
* __core__: This module contains basic implementations of the pseudo\-code for the algorithms described in AIMA4e. There are several goals:
    * Implementations are to adhere to the pseudo\-code as best as possible, in order to help aid understanding. 
      These are to be `basic` implementations, without additional features usually found in production code (e.g. logging, metrics gathering etc...)
      in order to help readers focus on the core aspects of an algorithm's implementation.
    * Provide simple mechanisms for configuring, extending, or making available alternatives to the core implementations (see __extra__).
    * Code duplication is permitted/encouraged if it helps aid understanding of an individual algorithm on its own 
      (i.e. makes it easier to understand due to being more cohesive).
    * No dependencies on third party libraries in this module.
* __extra__: While the __core__ module provides `basic` implementations of the algorithms, the __extra__ module is intended to allow for alternative implementations to demonstrate or try out ideas. For example, a more efficient or production ready version of an algorithm that diverges from the pseudo\-code description in the book. Dependencies on third party libraries are allowed in this module (e.g. [ANTLR](http://www.antlr.org/) is used to support parsing of logic expressions). 
* __gui__: Contains [JavaFX](http://docs.oracle.com/javase/8/javase-clienttechnologies.htm) based graphical user interfaces intended to provide visualizations of algorithms implemented in the __core__ and __extra__ modules.
* __test__: As the __core__ and __extra__ modules may provide alternatives implementations of the same underlying algorithm all tests are to be written up in this module (see [JUnit](http://junit.org)). Each implemented algorithm should at a minimum have a corresponding set of unit tests written for it.

One of the main goals of the AIMA4e branch is to provide implementations that improve upon those in the AIMA4e branch in some way. A few examples of this are:
* Implementations that are easier to understand/follow.
* Provide comprehensive support for generics in the search APIs.
* More robust implementations of the logic based inference algorithms (i.e can be used to solve more than just trivial problems).
* Address over/under flow issues in the probability APIs (i.e. the AIMA3e implementation just use `double` internally, which will encounter underflow issues for non-trivial problems - to address, consider working in log\-space or using a generics mechanism to provide different Number implementations to work with (e.g. BigDecimal, a Rational implementation etc...)).

### Build System
For __AIMA4e__, it was decided to switch to the [Gradle](http://gradle.org/) build system to avoid supporting several different systems going forward, which is what happened on __AIMA3e__ (i.e. [Eclipse IDE](http://www.eclipse.org/) project files, [Apache Ant](https://ant.apache.org/), and  [Maven](https://maven.apache.org/)). [Gradle](http://gradle.org/) works well from the command line and self installs when you download the project (you need to use the gradle wrapper \- `gradlew` \-, which is included in the root of the project). It also integrates well with the leading IDEs. Plugins are available for the [Eclipse IDE](http://www.eclipse.org/) and [NetBeans IDE](https://netbeans.org/) while the [IntelliJ IDEA](https://www.jetbrains.com/idea/) supports [Gradle](http://gradle.org/) out of the box.
