This section describes how to build and run the SymK Planner with some recommended configurations.

## Dependencies
Currently we only support Linux and MacOS systems. The following should install all necessary dependencies.
```console
sudo apt-get -y install cmake g++ make python3 autoconf automake
```
Note: SymK should compile on MacOS with the GNU C++ compiler and clang with the same instructions described in this section.

## Obtaining Symk
```console
git clone https://github.com/speckdavid/symk.git
cd symk/
```
## Compiling Symk

```console
./build.py 
```

## Searching for a single optimal plan
```console
./fast-downward.py domain.pddl problem.pddl --search "sym-bd()"
```

## Searching for the best k plans

Replace \*\*k\*\* with the desired number of plans.

```console
./fast-downward.py domain.pddl problem.pddl --search "symk-bd(plan_selection=top_k(num_plans=**k**))"
```