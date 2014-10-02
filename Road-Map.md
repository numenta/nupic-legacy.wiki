## Goals

### Documentation

- [Issues labeled `documentation`](http://status.numenta.org/issues#label=documentation)
- [Issues under `Documentation` milestone](http://status.numenta.org/search/milestone/Documentation)

- [ ] Design document for Network API

#### Tutorials
#### Example Code

- [![](http://status.numenta.org/github-badge/nupic.core/142.svg)](http://status.numenta.org/github-badge/nupic.core/142)
- [![](http://status.numenta.org/github-badge/nupic.core/176.svg)](http://status.numenta.org/github-badge/nupic.core/176)
- [![](http://status.numenta.org/github-badge/nupic/570.svg)](http://status.numenta.org/github-badge/nupic/570)
- [![](http://status.numenta.org/github-badge/nupic.core/175.svg)](http://status.numenta.org/github-badge/nupic.core/175)

#### Code Docstrings
#### Wiki Updates

* * *

### Build System

#### Testing

- [![](http://status.numenta.org/github-badge/nupic.core/10.svg)](http://status.numenta.org/github-badge/nupic.core/10)
- [![](http://status.numenta.org/github-badge/nupic.core/179.svg)](http://status.numenta.org/github-badge/nupic.core/179)
- [![](http://status.numenta.org/github-badge/nupic.core/183.svg)](http://status.numenta.org/github-badge/nupic.core/183)
- [![](http://status.numenta.org/github-badge/nupic.core/152.svg)](http://status.numenta.org/github-badge/nupic.core/152)
- [![](http://status.numenta.org/github-badge/nupic.core/182.svg)](http://status.numenta.org/github-badge/nupic.core/182)

#### `pip`

- [![](http://status.numenta.org/github-badge/nupic/1246.svg)](http://status.numenta.org/github-badge/nupic/1246)
  - [![](http://status.numenta.org/github-badge/nupic/1009.svg)](http://status.numenta.org/github-badge/nupic/1009)
  - [![](http://status.numenta.org/github-badge/nupic.tools/112.svg)](http://status.numenta.org/github-badge/nupic.tools/112)
  - [![](http://status.numenta.org/github-badge/nupic/1243.svg)](http://status.numenta.org/github-badge/nupic/1243)
  - [![](http://status.numenta.org/github-badge/nupic/1244.svg)](http://status.numenta.org/github-badge/nupic/1244)
  - [![](http://status.numenta.org/github-badge/nupic.core/168.svg)](http://status.numenta.org/github-badge/nupic.core/168)
  - [![](http://status.numenta.org/github-badge/nupic/1248.svg)](http://status.numenta.org/github-badge/nupic/1248)
  - [![](http://status.numenta.org/github-badge/nupic/1157.svg)](http://status.numenta.org/github-badge/nupic/1157)

#### C++11
#### Binary Releases

- [![](http://status.numenta.org/github-badge/nupic/1244.svg)](http://status.numenta.org/github-badge/nupic/1244)
- [![](http://status.numenta.org/github-badge/nupic/1243.svg)](http://status.numenta.org/github-badge/nupic/1243)
- [![](http://status.numenta.org/github-badge/nupic.core/77.svg)](http://status.numenta.org/github-badge/nupic.core/77)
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