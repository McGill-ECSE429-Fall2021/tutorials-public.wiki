WIP

# Introduction

# Getting Started with UPPAAL

### Download UPPAAL

1. Download the UPPAAL executable and jar from [here](https://uppaal.org/downloads/). You will need to fill in some personal information (Name, Job title, University, E-mail). You must also accept the license agreement and the privacy policy.
2. Unzip the downloaded file.
3. You may run the program by running the executeable or through the `.jar` file.

You may find extensive documentation for UPPAAL [here](https://docs.uppaal.org/).

### Simple Example

As a first step in our tutorial, we will go through a very simple UPPAAL example to better understand the things that UPPAAL is capable of doing.
I have included some pictures in this wiki entry, however, if you would like further visual details, as well as some additional content and explanations, you may watch the related tutorial session recording (November 16th).

#### Creating the transition system

1. Start by running UPPAAL. Make sure that you are on the __Editor__ tab.
2. Create a very simple transition system with 2 locations and one transition going from the initial location to the other location.
3. You may rename the initial state to _start_ and the final state to _end_.
4. The transition system should look like this:
TODO

#### Using the Simulator

1. Move to the **Simulator** tab and load the newly created model.
2. You should see one instance of your model (shown below), which will be named _Process_ by default.
TODO
3. Note that the location highlighted in red is the current location of the transition system.
4. The highlighted transition corresponds to the transition selected in the _Enabled Transitions_ pane:
TODO
5. At this stage you may play around with your model and run some transitions (you do not have too many options for this specific example).
6. A trace of the taken simulations will be shown in the _Simulation Trace_ pane on the left:
TODO
7. The same trace will also be shown in a more visual manner in the bottom pane (you may need to change its size to see something.
TODO

__NOTE:__ In the current example, the simulation possibilities are very limited. However, for the following example, and for the assignment, I suggest you explore the Simulation workspace thoroughly, as it may be very helpful to find potential problems with your model.

#### Check if a certain property holds for our automaton

For our simple example, we want to check whether the following property holds for our automaton:
```
It is possible to reach the location _end_ in our automaton
```

1. Open the __Verifier__ tab.
2. Find a formalization for the above property. In this case, the formalization is `E<> Process.end`. For further details concerning the syntax of the formalization, you may refer to the section below, as well as to the UPPAAL documentation.
3. Write the formalizatin in the _Query_ box.
4. You may add a comment containing the english language explanation of your query to make it easier to keep track of.
5. Check whether the query holds for our automaton by clicking on the __Check__ button. You should receive an output like this:
TODO
6. You may look at the trace that lead to the SAT/UNSAT conclusion by clicking on the __Get Trace__ button. This loads the trace into the __Simulator__ tab, where you can replay it, visualise it and analyse it. Once again, for this specific example, the trace is very simple (just a single transition).

### Query Syntax Reference

Here are some explanations for the common temporal logic operators in the query syntax handled by UPPAAL:

1. `E<> p` - Possibly : There exists _at least one path_ that contains _at least one state_ where **p** is satisfied.
2. `E[] p` - Potentially Always : There exists _at least one path_ where _all states_ satisfy **p**.
3. `A<> p` - Eventally: For _all paths_, there exists _at least one state_ where **p** is satisfied.
3. `A[] p` - Invariantly: For _all paths_, _all states_ satisfy **p**.


# Traffic Lights Example

**DISCLAIMER**: The example that I am proposiung below does not adequately represent real Traffic Lights. This is done on purpose in order to not give too many hints related to the assignment.

Here are two code snippets that describe the behavior of two traffic lights for an intersection.

```
// Traffic Light 1

// Initially, the RED light is on
request_1 := 1;
while(request_2 != 0);
// GREEN light is on
// YELLOW light is on
request_1 := 0;
// return to RED light
```

```
// Traffic Light 2

// Initially, the RED light is on
request_2 := 1;
while(request_1 != 0);
// GREEN light is on
// YELLOW light is on
request_2 := 0;
// return to RED light
```

