
# The SymK Planner [![Linux build](https://github.com/speckdavid/symk/workflows/Linux%20build/badge.svg)](https://github.com/speckdavid/symk/actions?query=workflow%3A%22Linux+build%22) [![MacOS build](https://github.com/speckdavid/symk/workflows/MacOS%20build/badge.svg)](https://github.com/speckdavid/symk/actions?query=workflow%3A%22MacOS+build%22)

SymK is a classic planner that can efficiently find a single optimal plan as well as a set of k best plans.

SymK supports several important and expressive extensions of classical planning that are rarely supported by other classical planners, such as conditional effects, axioms with derived predicates, and state-dependent action costs.

SymK includes several options to efficiently search for a useful set of plans, such as loopless/simple plans only, top-quality plans, or unordered plans. In addition, it is possible to specify a user-defined plan selector that filters plans according to the user's preferences.

## **Wiki hotlinks**
* [How to install and run SymK](Installation)

More too come... :^)

## License
SymK is built on top of [Fast Downward](http://www.fast-downward.org/) (20.06) and [Symbolic Fast Downward](https://people.cs.aau.dk/~alto/software.html). You can find all license details [here](https://github.com/speckdavid/symk/blob/master/LICENSE.md).

## Citation
If you use SymK in one of your research projects, please cite our [AAAI 2020 paper](https://speckdavid.github.io/assets/pdf/speck-etal-aaai2020.pdf):
```
@InProceedings{speck-et-al-aaai2020,
  author =       "David Speck and Robert Mattm{\"u}ller and Bernhard Nebel",
  title =        "Symbolic Top-k Planning",
  editor =       "Vincent Conitzer and Fei Sha",
  booktitle =    "Proceedings of the Thirty-Fourth {AAAI} Conference on
                  Artificial Intelligence ({AAAI} 2020)",
  publisher =    "{AAAI} Press",
  year =         "2020",
  pages =        "9967--9974"
}
```

Note that several components of SymK have been developed and published separately. The corresponding references can be found in the corresponding subsections of this wiki. We appreciate additional citations of these sources when used.