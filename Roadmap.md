# Roadmap
This page contains a summary of the main features we are working towards and might provide ideas for funding applications. 

The fact that an item is listed in this roadmap does not mean that it will necessarily happen. On the other hand, an item not being listed in the roadmap does not mean it cannot be included in the future. Note that the ideas here correspond to big features, smaller features will still be tracked in the [issue tracker](https://github.com/pybamm-team/PyBaMM/issues).

## Integration with other platforms
Currently PyBaMM runs on Python, though it can generate CasADI code (which runs on C). We would like to extend our capabilities so we can generate code for our models on other platforms. Some of the platforms we would like to integrate are
* Julia
* Simulink

## Improve documentation
We would like to improve the content, structure and presentation of the documentation. Some specific goals include:
* Self-hosting (similar to scipy)
* Better design
* Dependency trees
* Link to examples where various functionality is used (similar to scikit-learn)
* Show output and runtime of examples (notebooks and scripts) (similar to scikit-learn)

## Performance
We aim to continuously improve PyBaMM's performance. We monitor it via [airspeed velocity](https://asv.readthedocs.io/en/stable/), though at the moment the suite of benchmarks is a bit sparse. The work on this area has two main fronts: 1) improving the benchmark suit to monitor the code better 2) reformatting the backend of the code to make it more efficient.

## Suggestions
If you have any suggestions for this roadmap, please feel free to open a [discussion](https://github.com/pybamm-team/PyBaMM/discussions).