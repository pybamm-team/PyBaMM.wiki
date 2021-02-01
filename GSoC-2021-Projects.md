# PyBaMM

PyBaMM (Python Battery Mathematical Modelling) solves physics-based electrochemical DAE models by using state-of-the-art automatic differentiation and numerical solvers. The Doyle-Fuller-Newman model can be solved in under 0.1 seconds, while the reduced-order Single Particle Model and Single Particle Model with electrolyte can be solved in just a few milliseconds. Additional physics can easily be included such as thermal effects, fast particle diffusion, 3D effects, and more. All models are implemented in a flexible manner, and a wide range of models and parameter sets (NCA, NMC, LiCoO2, ...) are available. There is also functionality to simulate any set of experimental instructions, such as CCCV or GITT, or specify drive cycles.

## Getting started

New contributors should first read the [contributing guidelines](https://github.com/pybamm-team/PyBaMM/blob/develop/CONTRIBUTING.md) and be familiar with the basics of Git and Github.

# Projects

* [`ExperimentalData` class](#experimentaldata-class)
* [Twitter bot to run simulations](#twitter-bot-to-run-simulations)
* [Printing formatted equations](#printing-formatted-equations)
* [Integration with `impedance.py`](#integration-with-impedancepy)

## `ExperimentalData` class

When solving a PyBaMM model it generates a `Solution` object which can then be easily plotted, exported and manipulated. The goal of this project is to create an `ExperimentalData` class that imports real data and behaves like `Solution`, so experimental data can be easily plotted and compared with simulations.

### Difficulty

Easy

### Expected outcomes
* New `ExperimentalData` class fully integrated with the PyBaMM structure
* Relevant tests and docs for the class 

### Desired skills
- [x] Python
- [x] Experience in data processing

### Potential mentors
* [Ferran Brosa Planella](https://github.com/brosaplanella)
* [Robert Timms](https://github.com/rtimms)

## Twitter bot to run simulations

Implement a Twitter bot to which users can request PyBaMM simulations. The idea is that the user tweets to the bot with the specifications of the simulation and the bot then runs the simulation and tweets the results back.

### Difficulty
* Medium

### Potential mentors
* [Robert Timms](https://github.com/rtimms)

## Printing formatted equations

In PyBaMM, models are represented by expression trees. This allows the model to be defined independent of the user's choice of parameters, spatial discretization, numerical methods and so on, which are plugged in during model processing. The goal of this project is to implement a function that renders a given expression tree in a human-readable form (e.g. by using LaTeX to generate a pdf of the model equations).

### Difficulty
* Hard

### Potential mentors
* [Robert Timms](https://github.com/rtimms)

## Integration with `impedance.py`

The package [impedance.py](https://github.com/ECSHackWeek/impedance.py) is a Python package for electrochemical impedance spectroscopy (EIS) analysis. The goal is to make `impedance.py` able to call a PyBaMM model and generate a Nyquist plot, fit parameters... 

### Difficulty
* Medium

### Potential mentors
* [Ferran Brosa Planella](https://github.com/brosaplanella)
