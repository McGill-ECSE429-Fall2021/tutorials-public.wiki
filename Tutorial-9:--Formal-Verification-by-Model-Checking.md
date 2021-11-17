WIP

### Getting Started with UPPAAL

Download the UPPAAL executeable and jar from [here](https://uppaal.org/downloads/).

You may find extensive documentation for UPPAAL [here](https://docs.uppaal.org/).

### Queries reference

1. **E<> p** - Possibly : There exists _at least one path_ that contains _at least one state_ where **p** is satisfied.
2. **E[] p** - Potentially Always : There exists _at least one path_ where _all states_ satisfy **p**.
3. **A<> p** - Eventally: For _all paths_, there exists _at least one state_ where **p** is satisfied.
3. **A[] p** - Invariantly: For _all paths_, _all states_ satisfy **p**.