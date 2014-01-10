## Usability

samples
- compelling sample use case(s) for NuPIC, with clear documentation and instructions for running
- input and output are clear
- tutorial walks users through setting up all components of the sample app, including input, model parameters, swarming, and analysis of output
- addition of a visual component to sample through an add-on feature for graphing?

documentation
- complete and automated API docs of all public interfaces
- for both python and C++ code
- from scratch tutorial (maybe the same as the sample app) on getting data into NuPIC through the OPF, getting predictions out, swarming over the data, etc.

concrete API with docs
- Firm V1.0 API surrounding "core" of NuPIC, which will not change for a long time

easy install, easy build
- users can install NuPIC in their runtime environment
- users can build NuPIC in their development environment

separation of concerns (core algos vs encoders vs classifiers vs OPF, etc.)
- compartmentalization of key areas of NuPIC
- users can easily see the different parts of NuPIC by browsing the file system

## Transportability

nupic core that can run in different runtimes, given language bindings

common serialization format

canned binary distributions

## Hierarchy

tp

concrete API with docs
