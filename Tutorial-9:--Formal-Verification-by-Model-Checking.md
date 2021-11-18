WIP

# Introduction

# Getting Started with UPPAAL

### Download UPPAAL

Download the UPPAAL executeable and jar from [here](https://uppaal.org/downloads/).

You may find extensive documentation for UPPAAL [here](https://docs.uppaal.org/).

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

