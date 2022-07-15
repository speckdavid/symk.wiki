
## Symbolic Top-k Planner [![Linux build](https://github.com/speckdavid/symk/workflows/Linux%20build/badge.svg)](https://github.com/speckdavid/symk/actions?query=workflow%3A%22Linux+build%22) [![MacOS build](https://github.com/speckdavid/symk/workflows/MacOS%20build/badge.svg)](https://github.com/speckdavid/symk/actions?query=workflow%3A%22MacOS+build%22)

With Symk, it is possible to find a single optimal or a set of k different least-cost plans for a given classical planning task. 

Symk supports several important and expressive extensions of classical planning that are rarely supported by other classical planners, such as conditional effects, axioms with derived predicates, and state-dependent action costs.

Symk includes several options to efficiently search for a useful set of plans, such as loopless/simple plans only, top-quality plans, or unordered plans. In addition, it is possible to specify a user-defined plan selector that filters plans according to the user's preferences.

## **Wiki hotlinks**
* [How to install and run Symk](Installation)

## Main source:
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