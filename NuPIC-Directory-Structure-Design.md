This document should detail the directory structures for all NuPIC projects, including [`nupic.core`](), [`nupic`](), and eventually the `nupic.py` (bindings) and `nupic.py.client` (client) repositories whenever they exist. 

Conversations are occurring in several places right now:
- https://github.com/numenta/nupic/issues/724
- https://github.com/numenta/nupic/issues/624
- https://github.com/numenta/nupic/issues/591
- https://github.com/numenta/nupic.core/pull/33

## Current Structure (as of March 21, 2014)

### `nupic`

```
.
├── bin
├── build_system
├── conf
├── docs
├── examples
├── external
├── githooks
├── lang
├── nta (nupic.core)
├── py
├── qa
└── tests
```

### `nupic.core`

```
.
├── algorithms
├── apps
├── docs
├── engine
├── math
├── ntypes
├── os
├── regions
├── test
├── testeverything.out
├── types
└── utils
```

## Proposed Structure (Short Term)

### `nupic.core`

```
|-- doc
|-- external
|-- src
    |-- main
    |─- test
        |-- htmtest (a single test with basic operations of a htm)
        |-- testeverything (unit tests)
    |-- examples
|-- build
    |-- scripts
    |─- release ('nupic.core.a' library)
        |─- bin 
        |─- lib 
```
### `nupic.py`

Python bindings. Will be extracted from `nupic` in [step 4 of the extraction](https://github.com/numenta/nupic/wiki/nupic.core-Extraction-Plan#step-4-create-python-language-binding-and-client-library). 

Python algorithm implementations. Will be extracted from `nupic` in [step 4 of the extraction](https://github.com/numenta/nupic/wiki/nupic.core-Extraction-Plan#step-4-create-python-language-binding-and-client-library). 

Python OPF client. Will be extracted from `nupic` in [step 4 of the extraction](https://github.com/numenta/nupic/wiki/nupic.core-Extraction-Plan#step-4-create-python-language-binding-and-client-library). 

## Proposed Structure (Long Term)

TBD. This is the "pie in the sky" vision of NuPIC we want to aspire to, but we haven't all agreed to this vision yet, so we continue to focus on the short term structure. 