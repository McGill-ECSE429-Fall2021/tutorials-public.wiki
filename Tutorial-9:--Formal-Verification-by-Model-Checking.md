WIP

# Introduction

# Getting Started with UPPAAL

### 0. Download UPPAAL

1. Download the UPPAAL executable and jar from [here](https://uppaal.org/downloads/). You will need to fill in some personal information (Name, Job title, University, E-mail). You must also accept the license agreement and the privacy policy.
2. Unzip the downloaded file.
3. You may run the program by running the executeable or through the `.jar` file.

You may find extensive documentation for UPPAAL [here](https://docs.uppaal.org/).

### 1. Simple Example

As a first step in our tutorial, we will go through a very simple UPPAAL example to better understand the things that UPPAAL is capable of doing.
I have included some pictures in this wiki entry, however, if you would like further visual details, you may watch the related tutorial session recording (November 16th).


### Queries Reference

1. **E<> p** - Possibly : There exists _at least one path_ that contains _at least one state_ where **p** is satisfied.
2. **E[] p** - Potentially Always : There exists _at least one path_ where _all states_ satisfy **p**.
3. **A<> p** - Eventally: For _all paths_, there exists _at least one state_ where **p** is satisfied.
3. **A[] p** - Invariantly: For _all paths_, _all states_ satisfy **p**.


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

