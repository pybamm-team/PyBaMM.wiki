# PyBaMM

Improving battery technology is criticial as we transition to a green economy. Battery modeling helps to achieve this by reducing costs and increasing reliability and safety. The PyBaMM package provides an open-source framework for physics-based battery models and simulations, with a growing focus on real-world experiments and battery degradation.
While most of our development team works day-to-day on creating new models and better ways to solve them, the proposed projects (which do not require domain-specific knowledge) will be fantastic contributions to the general framework.

To find out more about PyBaMM, you can visit our website [pybamm.org](pybamm.org) or read our [paper](https://openresearchsoftware.metajnl.com/articles/10.5334/jors.309/).

## Getting started
We mostly communicate via Slack, so you should start off by [joining our Slack workspace](https://www.pybamm.org/contact) and heading to the `#gsoc-main` channel.

A comprehensive set of [example notebooks](https://github.com/pybamm-team/PyBaMM/tree/develop/examples/notebooks) is available for becoming familiar with PyBaMM.
Knowledge of battery physics or mathematical modeling is *not* required for any of the projects, but may be beneficial for the "EIS" project.

All coding will be done in Python, so contributors should have some proficiency in Python, or another object-oriented programming language.
Each project will follow test-driven development, and also involve writing clear documentation (via Sphinx) and examples (mainly in the form of jupyter notebooks) alongside the code. New contributors should make themselves familiar with this workflow.
Finally, new contributors should read the [contributing guidelines](https://github.com/pybamm-team/PyBaMM/blob/develop/CONTRIBUTING.md) and be familiar with the basics of Git and Github.

# Projects

* [Documentation](#documentation)

## Documentation

Improve documentation infrastructure by borrowing ideas from successful Python packages. Some ideas are:
* Self hosting (scipy)
* Better design
* Dependency trees
* Link to examples where various functionality is used (scikit-learn)
* Show output and runtime of examples (notebooks and scripts) (scikit-learn)

Note that the focus of this project is not on writing documentation but on improving the infrastructure around it.

### Expected outcomes
* Self-hosted documentation taking in the best ideas from other open-source projects

### Desired skills
* Hosting documentation on Sphinx
* Git version control, CI, testing

### Difficulty
* Medium. This project could be suitable for a 175h project, but can also be extended to a 350h project.

### Potential mentors
* [Robert Timms](https://github.com/rtimms)
* [Valentin Sulzer](https://github.com/tinosulzer)
* [Saransh Chopra](https://github.com/Saransh-cpp)
* [Priyanshu Agarwal](https://github.com/priyanshuone6)
