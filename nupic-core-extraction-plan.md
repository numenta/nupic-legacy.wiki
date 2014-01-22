## NuPIC Today

![NuPIC today](images/nupic-core-extraction-today.jpg)

## The Goal

![NuPIC today](images/nupic-core-extraction-goal.jpg)

## Step 1

1. Split `nupic` into two repositories
  - `nupic-core`
  - `nupic`
2. Update `nupic` build process to accommodate these changes
  - checkout and build `nupic-core` as a dependency
  - decide what a passing build means by these new standards

![NuPIC today](images/nupic-core-extraction-step1.jpg)

`nupic-core` will contain only C++ code with minimal dependencies. `nupic` will contain everything else currently within `nupic`.

## Step 2

Define, document, and publish official API for `nupic-core`. Once the API is official, the community can provide additional language bindings.

![NuPIC today](images/nupic-core-extraction-step2.jpg)

## Step 3

Split `nupic` into two repositories:
- `nupic-python`: contains only Python language bindings
- `nupic-python-client`: contains OPF, encoders, etc. used by Grok

Update CI process to accommodate three repositories
- Does a `nupic-core` change trigger builds for all repos synchronously?
- How does the bindings repo include the core?
- How does the python client include the bindings?

![NuPIC today](images/nupic-core-extraction-step3.jpg)

## Step 4

Translate necessary components from `nupic-python-client` into `nupic-core`:
- temporal pooler
- CLA model
- General encoders (?)

![NuPIC today](images/nupic-core-extraction-step4.jpg)

This will not change the `nupic-core` API.  This step could be done in parallel with the other steps above.