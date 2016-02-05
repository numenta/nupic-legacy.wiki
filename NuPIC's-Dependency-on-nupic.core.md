The `nupic` Python package depends on the `nupic.bindings` Python package that is built from the `nupic.core` repository. There are several ways in which `nupic.bindings` can be installed.

1. If `nupic.bindings` are already installed when installing `nupic` then no additional work will be done and the installed version will be used. This option should be used if you need a non-release version of `nupic.bindings` or are doing `nupic.core` development.
2. If `nupic.bindings` is not installed, then the `nupic` installation will attempt to install `nupic.bindings` from PyPI just like any other dependency. This happens without additional work and is how most users of NuPIC will get the bindings.

The Travis pipeline is set up to install `nupic.bindings` using the `nupic.core` repository SHA specified in the file `.nupic_modules` at the root of the `nupic` repository. This will download `https://s3-us-west-2.amazonaws.com/artifacts.numenta.org/numenta/nupic.core/nupic_core-<SHA>-<PLATFORM><BIT>.tar.gz`, where `SHA` is the `nupic.core` commit, `PLATFORM` is either "darwin" or "linux", and `BIT` is "64" (we do not publish 32 bit binaries at this time).

## Submitting changes upstream

First, commit your changes to `nupic.core` and submit a GitHub pull request in the `nupic.core` GitHub project.  Once merged, modify `.nupic_modules` in `nupic` to specify the appropriate `nupic.core` commit SHA and submit a GitHub pull request in the `nupic` project.