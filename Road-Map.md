# UNDER CONSTRUCTION

![Under construction](http://fc03.deviantart.net/fs70/i/2013/133/6/9/cuteness_under_construction_by_lightning28335-d654bv4.jpg)

# UNDER CONSTRUCTION

Some tasks do not have issues created yet, which is indicated by a checkbox beside the task. 

# TEMP

  - [![](http://status.numenta.org/github-badge/nupic/XXX.svg)](http://status.numenta.org/github-badge/nupic/XXX)
  - [![](http://status.numenta.org/github-badge/nupic.core/XXX.svg)](http://status.numenta.org/github-badge/nupic.core/XXX)

### Past Work
* Build System - pip installable, nupic build reuses binary from nupic.core
* Network API examples in Python and C++
* Design document for Network API
* Design for language-independent serialization format (#333)
* C++ test framework consensus / design
* Initial anomaly benchmark release
* Initial sensorimotor write up explaining implementation efforts so far
* New temporal memory implementation integrated with OPF and benchmarked against current algorithms
* Design swarming as a library

### Q4 2014 (Oct 1 - Dec 31)

* [Documentation efforts](http://status.numenta.org/issues#milestone=Documentation)
  - [![](http://status.numenta.org/github-badge/nupic/796.svg)](http://status.numenta.org/github-badge/nupic/796)
  - [![](http://status.numenta.org/github-badge/nupic/1121.svg)](http://status.numenta.org/github-badge/nupic/1121)
  - [![](http://status.numenta.org/github-badge/nupic/463.svg)](http://status.numenta.org/github-badge/nupic/463)
  - [![](http://status.numenta.org/github-badge/nupic/497.svg)](http://status.numenta.org/github-badge/nupic/497)
  - [![](http://status.numenta.org/github-badge/nupic/578.svg)](http://status.numenta.org/github-badge/nupic/578)
  - [![](http://status.numenta.org/github-badge/nupic/797.svg)](http://status.numenta.org/github-badge/nupic/797)
  - [![](http://status.numenta.org/github-badge/nupic/1050.svg)](http://status.numenta.org/github-badge/nupic/1050)
  - [![](http://status.numenta.org/github-badge/nupic/570.svg)](http://status.numenta.org/github-badge/nupic/570)
  - [![](http://status.numenta.org/github-badge/nupic/1230.svg)](http://status.numenta.org/github-badge/nupic/1230)
  - [![](http://status.numenta.org/github-badge/nupic.core/142.svg)](http://status.numenta.org/github-badge/nupic.core/142)

* [Installation](http://status.numenta.org/issues#milestone=Installation) and Build Issues
  - [![](http://status.numenta.org/github-badge/nupic/1417.svg)](http://status.numenta.org/github-badge/nupic/1417)
  - [![](http://status.numenta.org/github-badge/nupic/1243.svg)](http://status.numenta.org/github-badge/nupic/1243)
  - [![](http://status.numenta.org/github-badge/nupic/1244.svg)](http://status.numenta.org/github-badge/nupic/1244)
  - [![](http://status.numenta.org/github-badge/nupic.core/167.svg)](http://status.numenta.org/github-badge/nupic.core/167)
  - [![](http://status.numenta.org/github-badge/nupic.core/77.svg)](http://status.numenta.org/github-badge/nupic.core/77)

* Binary releases
* Language-independent serialization implemented, old method deprecated
* Initial code release of sensorimotor work
* Clean up regions implementations
* C++ test framework integrated and tests migrated
* Switch away from CLAModel to Network instances
* Pluggable encoders (possibly solved by using Network API?)
* Temporal prediction benchmark
* Implement swarming as a library

### Q1 2015 (Jan 1 - Mar 31)
* [Documentation efforts](http://status.numenta.org/issues#milestone=Documentation)
  - [![](http://status.numenta.org/github-badge/nupic/1320.svg)](http://status.numenta.org/github-badge/nupic/1320)
  - [![](http://status.numenta.org/github-badge/nupic/1365.svg)](http://status.numenta.org/github-badge/nupic/1365)
  - [![](http://status.numenta.org/github-badge/nupic/1380.svg)](http://status.numenta.org/github-badge/nupic/1380)
  - [![](http://status.numenta.org/github-badge/nupic.core/175.svg)](http://status.numenta.org/github-badge/nupic.core/175)
  - [![](http://status.numenta.org/github-badge/nupic.core/176.svg)](http://status.numenta.org/github-badge/nupic.core/176)

* [Installation](http://status.numenta.org/issues#milestone=Installation) and Build Issues
  - [![](http://status.numenta.org/github-badge/nupic/1248.svg)](http://status.numenta.org/github-badge/nupic/1248)
  - [![](http://status.numenta.org/github-badge/nupic/1303.svg)](http://status.numenta.org/github-badge/nupic/1303)

* Old serialization method removed from codebase
* Complete C++ implementation TM, SP, CLA Classifier, and encoders running inside Network API. This allows a C++ Network API example that mimics the Python example using hotgym.


## Table of Contents
- [Documentation](#documentation)
  - [API](#api)
  - [Example Code](#example-code)
  - [Tutorials](#tutorials)
  - [Code Docstrings](#code-docstrings)
  - [Wiki Updates](#wiki-updates)
- [Benchmarks](#benchmarks)
- [Build System](#build-system)
  - [pip](#pip)
  - [C++11](#c++11)
  - [Binary Releases](#build-releases)
- [Versioning](#versioning)
- [Algorithms](#algorithms)
  - [Sensorimotor Work](#sensorimotor-work)
- [Swarming](#swarming)
- [Serialization](#serialization)

## Documentation

### API

- [![](http://status.numenta.org/github-badge/nupic/463.svg)](http://status.numenta.org/github-badge/nupic/463)

### Example Code

- [![](http://status.numenta.org/github-badge/nupic.core/142.svg)](http://status.numenta.org/github-badge/nupic.core/142)
- [![](http://status.numenta.org/github-badge/nupic.core/176.svg)](http://status.numenta.org/github-badge/nupic.core/176)
- [![](http://status.numenta.org/github-badge/nupic/570.svg)](http://status.numenta.org/github-badge/nupic/570)
- [![](http://status.numenta.org/github-badge/nupic.core/175.svg)](http://status.numenta.org/github-badge/nupic.core/175)

### Tutorials

- [![](http://status.numenta.org/github-badge/nupic/1320.svg)](http://status.numenta.org/github-badge/nupic/1320)

### Code Docstrings

- [![](http://status.numenta.org/github-badge/nupic/497.svg)](http://status.numenta.org/github-badge/nupic/497)
- [![](http://status.numenta.org/github-badge/nupic/1230.svg)](http://status.numenta.org/github-badge/nupic/1230)

### Wiki Updates

- [![](http://status.numenta.org/github-badge/nupic/1121.svg)](http://status.numenta.org/github-badge/nupic/1121)
- [![](http://status.numenta.org/github-badge/nupic/796.svg)](http://status.numenta.org/github-badge/nupic/796)
- [![](http://status.numenta.org/github-badge/nupic/578.svg)](http://status.numenta.org/github-badge/nupic/578)
- [![](http://status.numenta.org/github-badge/nupic/1050.svg)](http://status.numenta.org/github-badge/nupic/1050)

## Benchmarks

- [ ] Initial anomaly benchmark release
- [ ] Temporal prediction benchmark

## Build System

### Testing

- [![](http://status.numenta.org/github-badge/nupic.core/10.svg)](http://status.numenta.org/github-badge/nupic.core/10)
- [![](http://status.numenta.org/github-badge/nupic.core/179.svg)](http://status.numenta.org/github-badge/nupic.core/179)
- [![](http://status.numenta.org/github-badge/nupic.core/183.svg)](http://status.numenta.org/github-badge/nupic.core/183)
- [![](http://status.numenta.org/github-badge/nupic.core/152.svg)](http://status.numenta.org/github-badge/nupic.core/152)
- [![](http://status.numenta.org/github-badge/nupic.core/182.svg)](http://status.numenta.org/github-badge/nupic.core/182)
- [ ] All C++ tests migrated to use new framework

### pip

- [![](http://status.numenta.org/github-badge/nupic/1246.svg)](http://status.numenta.org/github-badge/nupic/1246)
  - [![](http://status.numenta.org/github-badge/nupic/1009.svg)](http://status.numenta.org/github-badge/nupic/1009)
  - [![](http://status.numenta.org/github-badge/nupic.tools/112.svg)](http://status.numenta.org/github-badge/nupic.tools/112)
  - [![](http://status.numenta.org/github-badge/nupic/1243.svg)](http://status.numenta.org/github-badge/nupic/1243)
  - [![](http://status.numenta.org/github-badge/nupic/1244.svg)](http://status.numenta.org/github-badge/nupic/1244)
  - [![](http://status.numenta.org/github-badge/nupic.core/168.svg)](http://status.numenta.org/github-badge/nupic.core/168)
  - [![](http://status.numenta.org/github-badge/nupic/1248.svg)](http://status.numenta.org/github-badge/nupic/1248)
  - [![](http://status.numenta.org/github-badge/nupic/1157.svg)](http://status.numenta.org/github-badge/nupic/1157)

### C++11

- [![](http://status.numenta.org/github-badge/nupic/1264.svg)](http://status.numenta.org/github-badge/nupic/1264)
- [![](http://status.numenta.org/github-badge/nupic/1361.svg)](http://status.numenta.org/github-badge/nupic/1361)

### Binary Releases

- [![](http://status.numenta.org/github-badge/nupic/1244.svg)](http://status.numenta.org/github-badge/nupic/1244)
- [![](http://status.numenta.org/github-badge/nupic/1243.svg)](http://status.numenta.org/github-badge/nupic/1243)
- [![](http://status.numenta.org/github-badge/nupic.core/77.svg)](http://status.numenta.org/github-badge/nupic.core/77)
- [ ] nupic build reuses binary from nupic.core

## Versioning

- [![](http://status.numenta.org/github-badge/nupic/408.svg)](http://status.numenta.org/github-badge/nupic/408)

## Algorithms

- [ ] Clean up regions implementations
- [ ] Switch away from CLAModel to Network instances
- [ ] Pluggable encoders (possibly solved by using Network API?)
- [ ] Complete C++ implementation TM, SP, CLA Classifier, and encoders running inside Network API. This allows a C++ Network API example that mimics the Python example using hotgym.

### Sensorimotor Work

- [ ] Initial sensorimotor write up explaining implementation efforts so far
- [ ] New temporal memory implementation integrated with OPF and benchmarked against current algorithms
- [ ] Initial code release of sensorimotor work

## Swarming

- [![](http://status.numenta.org/github-badge/nupic/1236.svg)](http://status.numenta.org/github-badge/nupic/1236)

## Serialization

- [![](http://status.numenta.org/github-badge/nupic/333.svg)](http://status.numenta.org/github-badge/nupic/333)
- [ ] Language-independent serialization implemented, old method deprecated
- [ ] Old serialization method removed from codebase