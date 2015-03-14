# Setting up your AIMA3e Workspace.

The [latest release](https://github.com/ctjoreilly/aima-java/releases/latest) can be downloaded as a single compressed .zip file, from the project's releases page. 
You can also download the bleeding edge source from the [project's main page](https://github.com/ctjoreilly/aima-java) by clicking the `Download Zip` button towards the bottom right of the page.

Alternatively you can check out from the project's GitHub repository directly. See the following for useful instructions:
  * https://help.github.com/articles/set-up-git/
  * https://help.github.com/articles/which-remote-url-should-i-use
  
Once you've setup your workspace, the directory structure should be organized in the following manner:
```
<your-workspace-directory>/
    aima-core/
    aima-gui/
    aimax-osm/
```

_Note:_ There is also an `aima-all` project but you may ignore this as it is intended to only be used by the project's developers for creating releases.

The `aima-core` project is the baseline project that contains all the current implementations for the algorithms described in AIMA3e. 
It only depends on having a <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">Java Development Kit(JDK) 1.7</a> installed locally, if you want to edit/compile the provided Java files. For testing, the `aima-core` project is also dependent on <a href="http://www.junit.org/">JUnit</a> 
for running its test suite (the required library .jar files are included in the project's /lib directory). The `aima-gui` project depends on `aima-core` and contains example GUI and command line demonstrations of the algorithms defined in `aima-core`. The `aimax-osm` project is an extension project that demonstrates 
how the core algorithms can be used to create Navigation Applications using map data provided by the <a href="http://www.openstreetmap.org/">Open Street Maps</a> project.

The following instructions detail how to work with the provided projects via the command line using the <a href="http://ant.apache.org/">Ant</a> build system or by using one of the <a href="http://www.eclipse.org/">Eclipse</a> or <a href="https://www.jetbrains.com/idea/">IntelliJ</a> integrated development environments. Once you have everything setup correctly, example programs can be found in:<br>
* aima-gui/src/main/java/aima/gui/applications/
* aima-gui/src/main/java/aima/gui/demo (for command line demos)
* aimax-osm/src/main/java/aimax/osm/applications

Instructions:
* Using Ant
* Using Eclipse IDE
* Using IntelliJ IDEA
