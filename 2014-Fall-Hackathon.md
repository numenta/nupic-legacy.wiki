## Project Ideas

### 1. Parameter Optimizer

It would have simply 2 inputs:

1. Input vector size
2. column dimensions (1D, 2D, nD)

It would then display sane variable settings for all of the adjustable attributes of the SpatialPooler, and the TemporalMemory (and other components as needed). The display would be dynamic, so that changes would occur as a given user adjusted the 2 inputs.

Suggested platform is a Node.js web application that can be incorporated into one of our tooling servers so the functionality is always online and available to users without installing apps. 

Suggested by [David Ray](http://github.com/cogmission) on [nupic-hackers](http://lists.numenta.org/pipermail/nupic-hackers_lists.numenta.org/2014-September/002696.html). Subutai is willing to help identify the required logic for creating the optimized parameters at the hackathon. 