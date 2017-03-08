## Questions?

- Step 1: [Read the FAQ](Build-and-Installation-FAQ).
- Step 2: [Search the Forum](https://discourse.numenta.org/search?expanded=true&q=installation%20%23nupic)

# Contents
- [Currently Supported Platforms](#currently-supported-platforms)
- [Normal Installation](#normal-installation)
- [Compiling from Source Code](#compiling-from-source-code)
  - [NuPIC](#nupic)
  - [NuPIC Core](#nupic-core)
  - [Running Tests](#running-tests)
- [Platform-Specific Build Instructions](#platform-specific-build-instructions)
- [Using an IDE](#using-an-ide)
- [Contributing](#contributing)

* * *

## Currently Supported Platforms:

 * 64-bit Linux
 * 64-bit Windows
 * Mac OS X
 * [Docker](Install-NuPIC-using-Docker)

## Normal Installation

Simply follow the [installation instructions in the README](https://github.com/numenta/nupic#install).

----------------------

## Compiling from Source Code

### Compilation Guides

Some of these guides have not been updated for different platforms. If you find discrepancies, please update.
Compiling-NuPIC-on-Ubuntu-14

### Compile Dependencies

You will need to install the following dependencies in order to compile `nupic.core` and `nupic`:

 * [Python 2.7 & development headers](https://docs.python.org/devguide/setup.html#build-dependencies)
 * Compiler toolchain with support for C++11 such as GCC == 4.8 (Linux-only), MinGWPy GCC (Windows-only), or llvm/clang
 * `pycapnp==0.5.8`
 * Make
 * CMake
 * [Numpy](http://www.numpy.org/)

### Code Setup

#### Read-Only

If you're only interested in using NuPIC, you don't need a GitHub account to get a read-only checkout. You don't even need git. If you simply want to download the latest zip file with the complete source code, you can do so by following these links and extracting the resulting files to your files system:

- https://github.com/numenta/nupic.core/archive/master.zip
- https://github.com/numenta/nupic/archive/master.zip

If you want to use git:

* Follow the [Github instructions](https://help.github.com/articles/set-up-git) to set up git.
* Clone the nupic.core repository: `git clone https://github.com/numenta/nupic.core.git`
* Clone the nupic repository: `git clone https://github.com/numenta/nupic.git`

### Compiling

NuPIC is a pure python project, and [NuPIC Core]([NuPIC Core](https://github.com/numenta/nupic.core) is a C++ project with SWiG Python bindings that generates the `nupic.bindings` python extension. NuPIC depends upon this module for faster algorithm performance. All HTM algorithms are implemented in both places (Python and C++).

#### NuPIC

Move into the NuPIC installation directory and run the following command to build and install NuPIC onto your system:

```
    cd $NUPIC
    python setup.py develop --user
```

If you get a gcc exit code 1, you may consider running this instead:

    CC=clang CXX=clang++ python setup.py develop --user

If you are installing on Mac OS X, you should add the instruction `ARCHFLAGS="-arch x86_64"` before the python call:

    ARCHFLAGS="-arch x86_64" python setup.py develop --user

> _Note_: In the above instructions we are relying on the `--user` flag to install to a location in your home directory. Doing this, you may need to add this location to your `$PATH` and `$PYTHONPATH` environment variables.

Implicit in calling `python setup.py develop`, a release of `nupic.bindings` will be downloaded from https://pypi.python.org/pypi/nupic.bindings/ that matches the version specified in `requirements.txt`.  If, prior to installing `nupic`, you download, build, and install `nupic.bindings` from source, then you will have a `pre-release` version installed, as indicated by the `.dev0` suffix in the version.  The `nupic` installation process is cognizant of this and will not attempt to install `nupic.bindings` in the presence of a pre-release version and it is up to you, as the developer, to upgrade or downgrade `nupic.bindings` to match (or not, if you prefer).

If, after installing `nupic` without having already downloaded, built, and installed `nupic.bindings` from source and you decide to do so, you will need to explicitly remove the `nupic.bindings` release installed by `nupic` by [uninstalling NuPIC](Uninstalling-NuPIC).  Subsequent attempts to install, or re-install `nupic` will bypass the `nupic.bindings` installation process, and it is up to you to upgrade `nupic.bindings` separately.

Once it is installed, you can import NuPIC library to your python script using:

    import nupic

To ensure `nupic.bindings` was installed properly as well, try running:

    import nupic.math

This package uses the math module from `nupic.bindings`, and will fail if not installed properly.

For examples, tutorials, and screencasts about using NuPIC, see the [Using NuPIC](https://github.com/numenta/nupic/wiki/Using-NuPIC) wiki page.

#### NuPIC Core

The `nupic` repo is directly dependent on `nupic.core`. This relationship is defined in [NuPIC's Dependency on nupic.core](NuPIC's-Dependency-on-nupic.core)

**[View the `nupic.core` README for compilation instructions](https://github.com/numenta/nupic.core)**

And the [Platform-Specific Build Instructions](#platform-specific-build-instructions) section below for further information.

#### Running Tests

If you are going to run tests, you might need to add `py.test` to your `$PATH` for tests to run. This will be in different locations depending on your python environment, so we'll leave this up to you. Then you can run tests with the following command:

    ./scripts/run_nupic_tests.py [-u] [-i] [-w] [-a]

The options are for `-u` unit tests, `-i` integration tests, `-w` swarming tests, and `-a` all tests. Swarming tests require MySQL.

## Platform-Specific Build Instructions

Separate instructions are available for Running NuPIC on:

* [Linux, OSX, and Windows, using Docker](Install-NuPIC-using-Docker)
* [Ubuntu Linux](Installing-NuPIC-on-Ubuntu)
  * [Compiling-NuPIC-on-Ubuntu-14](Compiling-NuPIC-on-Ubuntu-14)
* [Mac OSX](Running-NuPIC-on-OS-X)
* [Windows](Running-NuPIC-on-Windows)
* [Raspberry Pi](Running-NuPIC-on-Raspberry-Pi)
* [Virtual Machine](Running-NuPIC-in-a-Virtual-Machine)
* [Cloud VPS - Amazon EC2, Google GCE, GROK](Running-NuPIC-on-Cloud---Amazon-EC2,-Google-GCE,-GROK)
* [Crouton (Ubuntu), Chromebook](Running-NuPIC-on-Crouton-Ubuntu-Chromebook)

For advanced build options, see [Development Tips](Development-Tips).

## Using an IDE

See our [Development Tips](https://github.com/numenta/nupic/wiki/Development-Tips) wiki page for details.

### To run the tests:

 * Run any [test](#run-the-tests) project from your IDE (check `output` panel to see the results).

## Contributing

If you think you might contribute code back to NuPIC, follow the instructions below.

* Create a [Github account](https://github.com/) if you don't have one already.
* Install [git](http://git-scm.com/). Learn more about git [here](https://www.atlassian.com/git/tutorials/).
* [Generate a key pair](https://help.github.com/articles/generating-ssh-keys) for Github
* Follow the [Github instructions](https://help.github.com/articles/fork-a-repo) to fork and clone the repository and set up an upstream remote.
* Clone your fork of `nupic` into your file system.

You may also find the [Numenta Developer Setup](Numenta-Developer-Setup) useful, although this is primarily an internal Numenta engineering reference.

<table>		
<tr>		
  <td>		
    <a href="Hierarchical-Temporal-Memory-Theory"><strong>HTM Theory</strong></a>		
  </td>		
  <td>		
    <a href="Hierarchical-Temporal-Memory-Theory"><img src="images/icons/left-arrow.png"/></a>		
  </td>		
  <td>		
    <a href="Home"><img src="images/icons/home.png"/></a>		
  </td>		
  <td>		
    <a href="Using-NuPIC"><img src="images/icons/right-arrow.png"/></a>		
  </td>		
  <td>		
    <a href="Using-NuPIC"><strong>Using NuPIC</strong></a>		
  </td>		
</tr>		
</table>
