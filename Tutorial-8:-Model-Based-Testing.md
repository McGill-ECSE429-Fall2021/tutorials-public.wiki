WIP

# Introduction

### What is Model-based Testing?
Model-based testing is a _grey-box testing approach_ that provides coverage _based on a model_ (a limited-knowledge representation) of the system-under-test. In this course (and for the purpose of this tutorial), we will use _a state model (statechart)_ of the system-under-test for model-based testing purposes.

### What is GraphWalker?
[GraphWalker](https://graphwalker.github.io/) is an open-source model-based testing tool. Users would use GraphWalker:
1. to create a statechart that they would like to test (in our case, using the GraphWalker Studio editor).
2. to generate paths through the statechart according to specified algorithms and end conditions.
3. to verify the correctness of the statechart implementation.

GraphWalker also offers a Maven plug-in for integration into Java Projects.

### What does this tutorial contain?
In this tutorial, we are given a system specification written in natural language. We will:
1. Create a corresponding statechart using GraphWalker.
2. Integrate the statechart into a Maven project. This will involve mapping the statechart components to Java.
3. Run tests on the Maven project using GraphWalker.

# Using GraphWalker Studio
This section contains instructions on how to use GraphWalker Studio to create a statechart for the system-under-test (SUT) described below.

### 0. System Specification

```
The system-under-test (SUT) is a car door.  is initially in a _closed_ state. The door may be _opened_
```

### 1. Install GraphWalker Studio

1. Download the `graphwalker-studio-4.3.1.jar` file located on the [GraphWalker GitHub page](https://github.com/GraphWalker/graphwalker-project/releases/tag/4.3.1)
2. Run the `.jar` file using the following command:
```
java -jar graphwalker-studio-4.3.1.jar
```
3. Navigate to [http://localhost:9090/studio.html](http://localhost:9090/studio.html) to access the GraphWalker Studio.

### 2. Create a model for the SUT in GraphWalker Studio

1. __Creating an empty model__: Click on the _+ button_ at the top left to create an empty model. This opens the __editor view__.
2. __Creating a vertex__: In the _editor view_ area, while holding the keyboard key _v_, click the left mouse button.
3. __Creating an edge__: In the _editor view_ area, while holding the keyboard key _e_,
    * click and hold the left mouse button on the source vertex.
    * drag the mouse cursor to the target vertex and release the left mouse button
4. __Adjusting the element names__: In the _editor view_ area,
    * select the element you wish to rename.
    * open the _side bar_ by clicking on the TODO button.
    * rename the element.
5. __Selecting the start element__: In the _editor view_ area,
    * select the start element.
    * open the _side bar_ by clicking on the TODO button.
    * toggle the _Start element_ switch.
    
A picture of a sample solution for the System Specification described above is located [here]() TODO.

### 3. Test your statechart. 

To do so, click on the _play_ button located at the left side of your window. This will start an animation that shows that GraphWalker is traversing your statechart.

TODO Play button image

### 4. Export a `.json` file for your statechart. 

Once your statechart is completed, you should export a corresonding `.json` file by clicking on the _save_ icon at the left of your window.

TODO Save button image

# Integrating GraphWalker into your Maven Project

### 1. Clone the template GraphWalker project

To start your implementation, you should clone the template graphWalker project located [here]()TODO. This repository contains two directories. The the `carDoor/` folder contains the java implementation of the system specified in the previous section. The `graphwalker/` folder contains a template repository where we will integrate the GraphWalker implementations.

You may also start a new GraphWalker Maven project from scratch by running the command below. This would generate a project with similar content, but it will not contain the implementation of the 
```
mvn archetype:generate -B \
-DarchetypeGroupId=org.graphwalker \
-DarchetypeArtifactId=graphwalker-maven-archetype \
-DgroupId=com.company -DartifactId=myProject \
-DarchetypeVersion=LATEST
```

### clone the template repo (source code for sut, json placeholder, empty interface impl)
#### insert mvn archetype command

### Add `.json` file to correct location

### mvn generate sources
#### try to run graphwalker:test. Will fail cuz interface not implmented

### implement interface by refering to source code
#### assertion at vertex
#### operation at edge

# Running test using GraphWalker

### graphwalker:test

### create a Runner for programatic calling and flexibility
#### mvn exec as main method

# Verbally discuss failure case, fault model