# Comments on architecture and design

## General goals
Architecture and design decisions within AIMA3e are driven by the following design goals:

1. Algorithms should semantically be implemented as close as possible to the textbook.

2. The design should be flexible and extendable. A wide range of experiments with existing algorithms should be supported as well as experiments with own extensions / variants of existing algorithms. 

3. Redundancy should be avoided where possible.

4. Object-oriented design is assumed to be key for reaching goals 2 and 3.

5. The implementation of the core algorithms should not depend on example applications, GUI stuff etc.

6. The implementation of the core algorithms should be efficient enough to be applicable in serious application
scenarios, not just for demonstration purposes.

Goals 2 and 3 force to add architecture to the set of algorithms presented in the textbook. Common aspects of algorithms must be factored out. In an object-oriented design (Goal 4) this leads to a distribution of responsibilities to different objects. This is why a one-to-one mapping from pseudocode to Java code cannot always be expected.


## Physical view

AIMA3e consists of three main sub-projects and an additional helper sub-project which form the top-level directories of the project:
* _aima-core_ (implements most algorithms from the textbook in an extendable and reusable way)
* _aima-gui_ (provides command line demos and graphical applications based on Swing and JavaFX)
* _aimax-osm_ (provides example applications based on OpenStreetMap data)
* _aima-all_ (provides ant-scripts for creating releases)

The sub-projects use [Maven directory layout](http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html). When defining source paths manually, remember that in most cases two directories are needed: `src/main/java` and `src/main/resources`. Sub-project _aima-core_ additionally contains unit test sources in directories `src/test/java` and `src/test/resources`.


## Logical view
### Sub-projects

The three main sub-projects are organized as layered architecture. There are no dependencies from bottom to top:

![AIMA3e sub-projects](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/uml/AIMA-Subprojects-PD.png)


### Naming conventions

The usual Java naming conventions are applied, especially:
* Package names are all lower case.
* Class and interface names are written in UpperCamelCase.
* Attribute, method, and variable names are written in lowerCamelCase.

For detailed rules on styling, see [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html).

Additionally, special endings are used for names of runnable classes with a static main method:
* ...App : An application with GUI (JavaFX or Swing).
* ...Demo : A command line demo program.

### Design patterns

To increase extendibility and readability at the same time, Gang-of-Four design patterns (see Design Patterns. Elements of Reusable Object-Oriented Software. Gamma et al.) are extensively used. Some examples are listed here:

* _Observer_
   * In [AbstractEnvironment](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/agent/impl/AbstractEnvironment.java), method `step`: Inform interested views about changes in the environment without becoming dependent on the concrete listener implementations.
   * In [NodeFactory](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/framework/NodeFactory.java) (part of every search implementation): Inform interested listeners about `getSuccessors` calls (e.g. for progress visualization) without becoming dependent on the concrete listener implementations.
   * In [CspSolver](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/csp/CspSolver.java): Support progress analysis and visualization.

* _Template Method_
   * In [AbstractEnvironment](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/agent/impl/AbstractEnvironment.java), method `step`: Implement agent simulation independent of what the agent sees and how his actions change the state in a concrete environment.
   * In [SimpleProblemSolvingAgent](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/agent/SimpleProblemSolvingAgent.java), method `act`: Provide a general implementation for (offline) problem solving and let subclasses decide, how to formulate a goal and a problem, and which search algorithm to use.
   * In [IterativeDeepeningAlphaBetaSearch](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/adversarial/IterativeDeepeningAlphaBetaSearch.java), method `makeDecision`: Provide a general game-independent implementation for making decisions in limited time and give room for tuning in specialized implementations.
   * In [AbstractBacktrackingSolver](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/csp/solver/AbstractBacktrackingSolver.java), method `backtrack`: Define a general backtracking strategy for CSPs independent from implementation details of heuristics and inference methods.

* _Factory Method_
   * In [IntegrableApplication](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-gui/src/main/java/aima/gui/fx/framework/IntegrableApplication.java), method `createRootPane`: Provide general infrastructure for an application and delegate the construction of the root pane content to subclasses. Here, method `start` is also an example of a template method.

* _Strategy_
  * In [FlexibleBacktrackingSolver](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/csp/solver/FlexibleBacktrackingSolver.java): Make algorithms for selecting variables, ordering domains, and inference easily exchangeable.

* _Bridge_
   * In [QueueBasedSearch](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/framework/QueueBasedSearch.java), [QueueSearch](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/search/framework/qsearch/QueueSearch.java): Separate node prioritization from controlling search execution. 

* _Builder_
   * [IntegratedAppBuilder](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-gui/src/main/java/aima/gui/fx/framework/IntegratedAppBuilder.java): Create an integrated demo application by registering classes of command line demos and FX demo applications and let a builder create a common menu-based starter for all those demos (e.g. [IntegratedAimaFxApp](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-gui/src/main/java/aima/gui/fx/applications/IntegratedAimaFxApp.java)).

   * [TaskExecutionPaneBuilder](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-gui/src/main/java/aima/gui/fx/framework/TaskExecutionPaneBuilder.java): Define logical elements for an application (parameters, methods for initialization and running the task, state view) on a high level of abstraction and let a builder do the rest (create panes and controls, arrange the elements, ...). See [VacuumAgentApp](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-gui/src/main/java/aima/gui/fx/applications/agent/VacuumAgentApp.java), method `createRootPane` for an example.

* _Adapter_
   * [MapAdapter](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-gui/src/main/java/aima/gui/fx/framework/IntegrableApplication.java): Provide a simple [Map](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/environment/map/Map.java) implementation for a complex Open Street Map based [OsmMap](https://github.com/aimacode/aima-java/blob/AIMA3e/aimax-osm/src/main/java/aimax/osm/data/OsmMap.java) and by that make real-world data available for aima-core [MapAgent](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/environment/map/MapAgent.java)s.

* _Visitor_
   * In [Model](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/java/aima/core/logic/propositional/kb/data/Model.java), method `isTrue(Sentence)`: Evaluate truth of different kinds of sentences without polluting sentence representation with evaluation code and without downcasts. 
   * In [OsmMap](https://github.com/aimacode/aima-java/blob/AIMA3e/aimax-osm/src/main/java/aimax/osm/data/OsmMap.java), method `visitEntities`: Give a wide range of processors access to the different map entities, e.g.
map renderers and export modules.

## Understanding the design

### General comment

As an extensive study of taxonomies of animals will not necessarily lead to a good understanding of a living ecosystem, understanding complex object-oriented software by just code reading is difficult, too. A hybrid approach of studying code and code documentation together with watching execution step by step by means of a debugger might have more chances of success. Command line demos (see package [demo](https://github.com/aimacode/aima-java/tree/AIMA3e/aima-gui/src/main/java/aima/gui/demo)) and unit tests (see package [unit](https://github.com/aimacode/aima-java/tree/AIMA3e/aima-core/src/test/java/aima/test/core/unit)) are good starting points. Breakpoints help to reach interesting execution phases quickly. 


### Comments on design decisions for special parts of the software

More detailed design documentation can be found at the following pages: 
* [[About the design of the agent framework|AIMA3e Agent Framework]]
* [[About the design of the search framework|AIMA3e Search Framework]]
* [[About the design of the CSP package|AIMA3e CSP Package]]
* [[About the design of the GUI FX framework|AIMA3e GUI FX Framework]]


