
# Symbolic Top-k Planner [![Linux build](https://github.com/speckdavid/symk/workflows/Linux%20build/badge.svg)](https://github.com/speckdavid/symk/actions?query=workflow%3A%22Linux+build%22) [![MacOS build](https://github.com/speckdavid/symk/workflows/MacOS%20build/badge.svg)](https://github.com/speckdavid/symk/actions?query=workflow%3A%22MacOS+build%22)

With Symk, it is possible to find a single optimal or a set of k different least-cost plans for a given classical planning task. 

Symk supports several important and expressive extensions of classical planning that are rarely supported by other classical planners, such as conditional effects, axioms with derived predicates, and state-dependent action costs.

Symk includes several options to efficiently search for a useful set of plans, such as loopless/simple plans only, top-quality plans, or unordered plans. In addition, it is possible to specify a user-defined plan selector that filters plans according to the user's preferences.

## Quick Start
This section describes how to build and run the SymK Planner with some recommended configurations.

### Dependencies
Currently we only support Linux and MacOS systems. The following should install all necessary dependencies.
```console
$ sudo apt-get -y install cmake g++ make python3 autoconf automake
```
 
### Compiling the Top-k Planner

```console
$ ./build.py 
```

### Search for a single plan
```console
$ ./fast-downward.py domain.pddl problem.pddl --search "sym-bd()"
```

### Search for the best k plans

Replace **k** with the desired number of plans.

```console
$ ./fast-downward.py domain.pddl problem.pddl --search "symk-bd(plan_selection=top_k(num_plans=**k**))"
```

