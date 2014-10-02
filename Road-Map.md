## Goals

### Documentation

- [Issues labeled `documentation`](http://status.numenta.org/issues#label=documentation)
- [Issues under `Documentation` milestone](http://status.numenta.org/search/milestone/Documentation)

- [ ] Design document for Network API

#### Tutorials
#### Example Code

- [ ] [Create pure C++ example code for Network API](https://github.com/numenta/nupic.core/issues/142)
- [ ] [Create complete C++ demo for Network API for a real problem](https://github.com/numenta/nupic.core/issues/176)
- [ ] [Create a network example with hierarchy](https://github.com/numenta/nupic/issues/570)
- [ ] [Create command line example for Network API](https://github.com/numenta/nupic.core/issues/175)

#### Code Docstrings
#### Wiki Updates

* * *

### Build System

#### Testing

- [ ] [C++ unit tests generate xUnit style reports](https://github.com/numenta/nupic.core/issues/10)
- [ ] [Integrate Google Test and port all tests in `testeverything`](https://github.com/numenta/nupic.core/pull/179)
- [ ] [Unit test super issue](https://github.com/numenta/nupic.core/issues/183)
- [ ] [Publish latest unit test reports](https://github.com/numenta/nupic.core/issues/152)
- [ ] [Figure out how to run negative tests in gtest](https://github.com/numenta/nupic.core/issues/182)

#### `pip`

- [ ] ["pip install nupic" (super issue)](https://github.com/numenta/nupic/issues/1246)

#### C++11
#### Binary Releases

- [ ] [Update pipeline to create OS X binary distribution that can be used by pip during OSX installation](https://github.com/numenta/nupic/issues/1244)
- [ ] [Update pipeline to create Linux binary distribution that can be used by pip during linux installation](https://github.com/numenta/nupic/issues/1243)
- [ ] [`nupic.core` is installable as a standalone library](https://github.com/numenta/nupic.core/issues/77)
- [ ] nupic build reuses binary from nupic.core

* * *

### Algorithms

#### Initial Sensorimotor Write-Up
#### Code Release of Sensorimotor Work

* * *

### Swarming

#### Design New Swarming Library
#### Implement New Swarming Library

* * *

### Serialization

- [ ] [Evaluate options for a language-independent checkpoint/serialization format for the CLA](https://github.com/numenta/nupic/issues/333)

* * *

## Milestones (currently being updated)

- Q3 2014 (July 1 - Sept 30)
    - Initial anomaly benchmark release
    - Initial sensorimotor write up explaining implementation efforts so far
    - New temporal memory implementation integrated with OPF and benchmarked against current algorithms
    - Design [swarming as a library](https://github.com/numenta/nupic/issues/1236)
- Q4 2014 (Oct 1 - Dec 31)
    - Documentation efforts
    - Language-independent serialization implemented, old method deprecated
    - Initial code release of sensorimotor work
    - Clean up regions implementations
    - C++ test framework integrated and tests migrated
    - Switch away from CLAModel to Network instances
    - Pluggable encoders (possibly solved by using Network API?)
    - Temporal prediction benchmark
    - Implement [swarming as a library](https://github.com/numenta/nupic/issues/1236)
- Q1 2015 (Jan 1 - Mar 31)
    - Documentation efforts
    - Old serialization method removed from codebase
    - Complete C++ implementation TM, SP, CLA Classifier, and encoders running inside Network API. This allows a C++ Network API example that mimics the Python example using hotgym.

## Other

- [Introduce Proper Versioning Strategy](Road-Map#introduce-proper-versioning-strategy)
- [Continuous Test Reporting and Archiving](Road-Map#continuous-test-reporting-and-archiving)

### [Introduce Proper Versioning Strategy](https://issues.numenta.org/browse/NPC/component/10015)

**Status:** Open

**Description:** We need to have a standard versioning and release strategy, to include major/minor version numbers and point releases (bugfixes). This will help us plan our project better, especially if we take advantage of the JIRA tools available for software milestones and versions.

**Tasks:**
- [Configure JIRA to define versions and features of versions for better tracking](https://issues.numenta.org/browse/NPC-330)
- [Take advantage of Github Releases](https://issues.numenta.org/browse/NPC-331)
- [Reorganize Roadmap based on releases](https://issues.numenta.org/browse/NPC-332)

### [Continuous Test Reporting and Archiving](https://issues.numenta.org/browse/NPC/component/10016)

**Status:** Open

**Description:** While we do run tests, the coverage is bad, and the report doesn't go anywhere. For every build that runs against master, we should publish reports that are easily accessible from numenta.org. Once these reports exist, we can start keeping track of trends within our builds like duration and test coverage percentage.

**Tasks:**
- [Publish test results and coverage reports to S3](https://issues.numenta.org/browse/NPC-333)
- [Create an easily navigable index for these reports to visitors can peruse the history](https://issues.numenta.org/browse/NPC-334)
- [Create trend reports, to include alerts when coverage decreases](https://issues.numenta.org/browse/NPC-335)
- [Unit test output should be xunit format so CI can properly report errors](https://issues.numenta.org/browse/NPC-114)
- [Trend report on build duration](https://issues.numenta.org/browse/NPC-336)

## Backlog of Upcoming Issues
- Pure C++ implementation
- Language bindings for arbitrary languages
- Language-independent serialization format
- Backwards-compatibility promise for future 1.X.X releases
- Windows support
- Builds and tests in all major environments
- [Extensible experiment framework](https://github.com/numenta/nupic/issues/1080)
- Clean up extension interfaces
- [NuPIC is installable with pip](https://github.com/numenta/nupic/issues/1246)
- Implement other standard ML algorithms as OPF models
- Create standard benchmarks for CLA model vs other models
- Create new encoders and metrics