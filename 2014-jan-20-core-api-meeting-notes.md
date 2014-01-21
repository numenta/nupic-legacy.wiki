> This meeting was called to discuss moving forward with an extraction of the "core" NuPIC API C++ codebase from the current `nupic` repository, which was the [#1 request of the NuPIC community when polled](http://lists.numenta.org/pipermail/nupic_lists.numenta.org/2014-January/002527.html).

## Goals of the Meeting
- Define technical tasks required for extraction of 
- Concrete, tangible tasks for the advancement of the API and the extraction of nupic-core

## In Attendance
- Subutai Ahmad
- Scott Purdy
- Austin Marshall
- Matt Taylor

## Terms
- `nupic-core`: refers to the C++ codebase within NuPIC, which will be extracted into its own repository and contain its own API
- `nupic`: the current NuPIC codebase as it is today, containing all C++ and Python code.

## Topics Discussed
- Extraction of C++ Core into `nupic-core`
- Definition of `nupic-core` API
- Renaming terms
- How to handle encoders during extraction
- Standardized serialization
- CMake

## `nupic-core` Defined

`nupic-core` should contain only C++ code, and will eventually contain all the algorithms within NuPIC. It must has as few dependencies as possible (boost is one that will be hard to do without). There must be a high bar for code changes within this repository, as it will be the central engine of NuPIC, and any changes (no matter how insignificant) could have an impact on the performance of the CLA.

## C++ Core Extraction

Some things that currently exist in python code should eventually be translated into `nupic-core` as pure C++:
- current "temporal pooler" code in python algorithms
- core encoders: some of them are general enough to exist within `nupic-core`, and will likely be reused by many client projects.
- CLA Model, currently in python

- Users can provide their own TP or SP in whatever language they wish
- High-level and Low-level APIs
  - Network API: high level
  - Direct TP/SP API: low level
- Should support "Flow Based Programming" model
  - Anyone can create their own client code

Would be very straightforward to extract C++ core now
- temporal pooler would still be in python
- more complex because of dependency issues
- how do we update CI and define a passing build
- Python codebase will still need to compile nupic-core
- Could be done in a few days
- nta dir has all C++ (the core)
- python bindings are in lang/py

C++ Core currently contains:
- support routines (sparce matrix libs, os timers, etc.)
- spacial pooler (still some indiscrepancies between python and C++)
- Network API (Link, Region, etc.)

Encoders
- Want to enable users to write their own encoders in whatever language they want
- Regions are pluggable (can write in language of choice as long as bindings exist)
- Many are very specialized and don't below in nupic-core
- Regions work in a self-discover fashion
- Encoders must be hard-coded in an init file currently
- Scott wants to allow importing encoders to pass into nupic-core instead of a discovery system

Technical Details of Extraction
1. Create new repo called `nupic-core`
2. git fork nupic
3. push new fork into nupic-core
  - we want to try to keep history in both repos, but decrease repo size for nupic-core (we don't want the externals history, for example, and we can remove it)

Repercussions of the split
- do we need a code freeze?
- need to identify new CI process
- nupic-core needs its own set of tests
- nupic-python must build nupic-core and run its own tests

Serialization
- Currently the python client pickles it and saves to disk, which is included in checkpoint
- Network can be saved (network.save()), which calls each Region's save routine
  - Each Region is responsible for its own serialization / deserialization
  - PyRegion's implementation pickles as described below
- Region implementation must define serialization
- Longer term, we need a language-agnostic serialization format within nupic-core
- As long as a Network is serialized using standard encoders included in nupic-core, it should be transportable. If user provides custom encoders, it will not be transportable.

CMake
- Would make the build simpler
- Like a meta-make
- Creates different developer environments


Name changes
Before we solidify the nupic-core API, we should use this opportunity to make name changes.
- Temporal Pooler might be renamed
- Region in Network API might change
