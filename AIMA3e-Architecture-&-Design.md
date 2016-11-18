# Comments on architecture and design

## Physical view

AIMA3e consists of three main sub-projects and an additional helper sub-project which form the top-level directories of the project:
* _aima-core_ (implements most algorithms from the textbook in an extendable and reusable way)
* _aima-gui_ (provides command line demos and graphical applications based on Swing and JavaFX)
* _aimax-osm_ (provides example applications based on OpenStreetMap data)
* _aima-all_ (provides ant-scripts for creating releases)

The sub-projects use [Maven directory layout](http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html). When defining source paths manually, remember that in most cases two directories are needed: `src/main/java` and `src/main/resources`. Sub-project _aima-core_ additionally contains unit test sources in directories `src/test/java` and `src/test/resources`.


## Logical view

The three main sub-projects are organized as layered architecture. There are no dependencies from bottom to top:

![AIMA3e sub-projects](https://github.com/aimacode/aima-java/blob/AIMA3e/aima-core/src/main/uml/AIMA-Subprojects-PD.png)

For comments on the agent framework design, see  [[About the design of the agent framework|AIMA3e Agent Framework]].

For comments on the search framework design, see [[About the design of the search framework|AIMA3e Search Framework]].



