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

### System Specification

### Install GraphWalker Studio

### Create model in GraphWalker Studio 
#### link to "how to use Studio"

### Export `.json` file

# Integration GraphWalker into Maven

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