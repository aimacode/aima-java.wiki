### Project Organization
__AIMA4e__ is organized into 3 modules:  
* __core__: TODOD
* __extra__: TODO
* __gui__: TODO

### Build System
For __AIMA4e__, it was decided to switch to the [Gradle](http://gradle.org/) build system to avoid supporting several different systems going forward, which is what happened on __AIMA3e__ (i.e. [Eclipse IDE](http://www.eclipse.org/) project files, [Apache Ant](https://ant.apache.org/), and  [Maven](https://maven.apache.org/)). [Gradle](http://gradle.org/) works well from the command line and self installs when you download the project (you need to use the gradle wrapper \- `gradlew` \-, which is included in the root of the project). It also integrates well with the leading IDEs. Plugins are available for the [Eclipse IDE](http://www.eclipse.org/) and [NetBeans IDE](https://netbeans.org/) while the [IntelliJ IDEA](https://www.jetbrains.com/idea/) supports [Gradle](http://gradle.org/) out of the box.
