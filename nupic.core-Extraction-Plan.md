* * *

## NuPIC Today

![NuPIC today](images/nupic-core-extraction-today.jpg)

- One repo: [`nupic`](https://github.com/numenta/nupic)
- primary interface: python
  - all examples are python
  - all tutorials are python
- underlying C++ interface that no one uses
- C++ is compiled with SWIG with python bindings

## The Goal

![NuPIC today](images/nupic-core-extraction-goal.jpg)

- `nupic.core` contains all C++
  - all algorithms are implemented in C++
  - complete API documentation
  - tutorials for direct usage of C++ API with C++ client
  - tutorial for creating language bindings
- python binding and client created from `nupic` project python code
  - community is responsible for creating bindings and clients in other environments
- undecided whether language bindings and clients will be combined or in different repos
- undecided naming scheme for bindings and clients, but we should provide guidance with python

# Step 1: Initial Split

Work for this step is scheduled for:
- Sprint 15:
  - [nupic work](https://github.com/numenta/nupic/issues?direction=desc&milestone=9&state=open)
  - [nupic.core work](https://github.com/numenta/nupic.core/issues?milestone=1&page=1&state=open)
- Sprint 16:
  - [nupic work](https://github.com/numenta/nupic/issues?milestone=10&state=open)
  - [nupic.core work](https://github.com/numenta/nupic.core/issues?milestone=2&state=open)
- Sprint 17:
  - [nupic work](https://github.com/numenta/nupic/issues?milestone=11&state=open)
  - [nupic.core work](https://github.com/numenta/nupic.core/issues?milestone=3&state=open)

### Summary of initiatives:

1. ~~Split `nupic` into two repositories~~
  - `nupic.core`
  - `nupic`
2. ~~Update `nupic` build process to accommodate these changes~~
  - ~~checkout and build `nupic.core` as a dependency~~
  - ~~decide what a passing build means by these new standards~~
3. Establish an independent `nupic.core` build process
  - have `nupic` start using the `nupic.core` build instead of building it itself

![NuPIC today](images/nupic-core-extraction-step1.jpg)

`nupic.core` will contain only C++ code with minimal dependencies. `nupic` will contain everything else currently within `nupic`.

### Tasks:
- ~~Clean up existing build script [nupic #583](https://github.com/numenta/nupic/issues/583)~~
- ~~Remove all python traces from nupic in preparation for nupic.core [nupic #584](https://github.com/numenta/nupic/issues/584)~~
- ~~Create nupic.core repository in github [nupic #585](https://github.com/numenta/nupic/issues/585)~~
- ~~Remove C++ code from nupic repository and add nupic.core dependency [nupic #587](https://github.com/numenta/nupic/issues/587)~~
- ~~Ensure nupic python tests pass after nupic.core dependency has been added [nupic #588](https://github.com/numenta/nupic/issues/588)~~
- ~~Create a mechanism to update the nupic.core dependency from nupic with every push to nupic.core master [#590](https://github.com/numenta/nupic/issues/590)~~
- Document the proposed directory structure for nupic.core and nupic [#591](https://github.com/numenta/nupic/issues/591)
- Establish independent nupic.core build process [nupic.core #4](https://github.com/numenta/nupic.core/issues/4)
- ~~Update nupic build to CMake [nupic #647](https://github.com/numenta/nupic/issues/647)~~
  - ~~Travis runs cmake builds in clang & gcc~~
  - ~~Update README build instructions for cmake~~
  - ~~Deprecates `build.sh` process in favor of cmake~~
- Remove old build process and artifacts from nupic [nupic #673](https://github.com/numenta/nupic/issues/673)
- Run nupic.core build and tests in Travis-CI [nupic.core #5](https://github.com/numenta/nupic.core/issues/5)
- Ensure all C++ tests pass within new core c-only project [nupic.core #9](https://github.com/numenta/nupic.core/issues/9)
- Implement new directory structures
  - for nupic [nupic #624](https://github.com/numenta/nupic/issues/624)
  - for nupic.core [nupic.core #15](https://github.com/numenta/nupic.core/issues/15)
- Switch `nupic` to use the `nupic.core` build system [nupic #625](https://github.com/numenta/nupic/issues/625)

# Step 2

Work for this step has not been scheduled yet.

### Summary of initiatives:

Define, document, and publish official API for `nupic-core`. Once the API is official, the community can provide additional language bindings.

![NuPIC today](images/nupic-core-extraction-step2.jpg)

# Step 3

Work for this step has not been scheduled yet.

### Summary of initiatives:

1. Split `nupic` into two repositories:
  - `nupic-python`: contains only Python language bindings
  - `nupic-python-client`: contains OPF, encoders, etc. used by Grok

1. Update CI process to accommodate three repositories
  - Does a `nupic-core` change trigger builds for all repos synchronously?
  - How does the bindings repo include the core?
  - How does the python client include the bindings?

![NuPIC today](images/nupic-core-extraction-step3.jpg)

# Step 4

Translate necessary components from `nupic-python-client` into `nupic-core`:
- temporal pooler
- CLA model
- General encoders (?)

![NuPIC today](images/nupic-core-extraction-step4.jpg)

This will not change the `nupic-core` API.  This step could be done in parallel with the other steps above.