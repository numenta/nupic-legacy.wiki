### The NuPIC-Discuss Mailing List

We have several mailing list for the NuPIC community, one of which is general discussion of NuPIC, which includes installation and build questions. If you have questions about getting NuPIC up-and-running, or just want to lurk and read others discuss it, you can sign up for the [nupic-discuss mailing list here](http://lists.numenta.org/mailman/listinfo/nupic_lists.numenta.org). This is the most active mailing list, and you should get a response to your question soon.

* * *

# Contents
- [Binary Installation](#binary-installation)
  - [Ports](#ports)
- [Installation from Source Code](#installation-from-source-code)
  - [Ready-Only](#read-only)
  - [For Potential Contributors](#for-potential-contributors)
- [Build & Installation](#build--installation)
  - [Currently supported platforms](#currently-supported-platforms)
  - [Dependencies](#dependencies)
  - [Environment](#environment)
  - [Installation](#installation)
  - [Platform-Specific Build Instructions](#platform-specific-build-instructions)
  - [Using an IDE](#using-an-ide)
- [Relationship with `nupic.core`](#relationship-with-nupiccore)

* * *

## Binary Installation

For binary installations, please see the [README](https://github.com/numenta/nupic/blob/master/README.md) instructions, or watch these videos:

[![Installing NuPIC on OS X](http://img.youtube.com/vi/6OPTMDO17XI/hqdefault.jpg)](https://www.youtube.com/watch?v=6OPTMDO17XI)

[![Installing NuPIC on Ubuntu](http://img.youtube.com/vi/1fIpgXHXAZA/hqdefault.jpg)](https://www.youtube.com/watch?v=1fIpgXHXAZA)

#### Ports

We support several official [NuPIC HTM Ports](HTM-Ports), in languages such as Java and Clojure, and welcome many more!

## Installation from Source Code

### Read-Only

If you're only interested in using NuPIC, you don't need a GitHub account to get a read-only checkout.

* Follow the [Github instructions](https://help.github.com/articles/set-up-git) to set up git.
* Clone the repository: `git clone https://github.com/numenta/nupic.git`

### For Potential Contributors

If you think you might contribute code back to NuPIC, follow the instructions below.

* Create a [Github account](https://github.com/) if you don't have one already.
* Install [git](http://git-scm.com/). Learn more about git [here](https://www.atlassian.com/git/tutorials/).
* [Generate a key pair](https://help.github.com/articles/generating-ssh-keys) for Github
* Follow the [Github instructions](https://help.github.com/articles/fork-a-repo) to fork and clone the repository and set up an upstream remote.
* Clone your fork of `nupic` into your file system.


## Build & Installation

### Currently supported platforms:

 * 64-bit Linux (but Ubuntu 14.10 does not compile)
 * Mac OS X
 * [VM images](https://github.com/numenta/nupic/wiki/Running-Nupic-in-a-Virtual-Machine)

### Dependencies:

 * [Python 2.7 & development headers](https://docs.python.org/devguide/setup.html#build-dependencies)
 * Compiler toolchain with support for C++11 such as GCC == 4.8 (Linux-only), or llvm/clang
 * Make
 * CMake
 * [Numpy](http://www.numpy.org/)

The `python` dependencies are included in platform-specific repositories for convenience. Installing from these repositories is not required if the dependencies defined above have been manually installed or already exist on your system.

* [nupic-linux64](https://github.com/numenta/nupic-linux64) for 64-bit Linux systems
* [nupic-darwin64](https://github.com/numenta/nupic-darwin64) for 64-bit OS X systems

### Environment

If you are going to run tests, you might need to add `py.test` to your `$PATH` for tests to run. This will be in different locations depending on your python environment, so we'll leave this up to you. 

### Installation

Move into the NuPIC installation directory and run the following command to build and install NuPIC onto your system:

    cd $NUPIC
    python setup.py install

If you get a gcc exit code 1, you may consider running this instead:

     [sudo] CC=clang CXX=clang++ python setup.py install --user

If you are installing on Mac OS X, you should add the instruction `ARCHFLAGS="-arch x86_64"` before the python call:

    ARCHFLAGS="-arch x86_64" python setup.py install

Alternatively, you can use the `develop` command to link to Python source code in place. This is useful if you are changing NuPIC Python code because you don't need to recompile between changes.

    python setup.py develop

> _Note_: If you get a "permission denied" error when using the setup commands above, you may add the `--user` flag to install to a location in your home directory, which should resolve any permissions issues. Doing this, you may need to add this location to your PATH and PYTHONPATH. Alternatively, you can run this with `sudo` (not recommended).

Once it is installed, you can import NuPIC library to your python script using:

    import nupic

For examples, tutorials, and screencasts about using NuPIC, see the [Using NuPIC](https://github.com/numenta/nupic/wiki/Using-NuPIC) wiki page.

### Platform-Specific Build Instructions

Separate instructions are available for Running NuPIC on: 
* [Linux, OSX, and Windows, using Docker](Install-NuPIC-using-Docker)
* [Ubuntu Linux](Installing-NuPIC-on-Ubuntu)
* [Mac OSX](Running-NuPIC-on-OS-X)
* [Windows](running-nupic-on-windows) (experimental)
* [Raspberry Pi](Running-NuPIC-on-Raspberry-Pi)
* [Virtual Machine](Running-NuPIC-in-a-Virtual-Machine)
* [Cloud VPS - Amazon EC2, Google GCE, GROK](Running-NuPIC-on-Cloud---Amazon-EC2,-Google-GCE,-GROK)
* [Crouton (Ubuntu), Chromebook](Running-NuPIC-on-Crouton-Ubuntu-Chromebook)

For advanced build options, see [Development Tips](Development-Tips).

#### To run the tests:

    # Python HTM Network API tests
    $NUPIC/bin/py_region_test

    # Python unit tests
    $NUPIC/scripts/run_nupic_tests -u --coverage

    # Python integration tests
    $NUPIC/scripts/run_nupic_tests -i --coverage

    # Python swarming tests (requires mysql)
    $NUPIC/scripts/run_nupic_tests -w --coverage

    # Run all tests!
    $NUPIC/scripts/run_nupic_tests --all --coverage

### Using an IDE

See our [Development Tips](https://github.com/numenta/nupic/wiki/Development-Tips) wiki page for details.

#### To run the tests:

 * Run any [test](#run-the-tests) project from your IDE (check `output` panel to see the results).


## Relationship with `nupic.core`

The `nupic` repo is directly dependent on `nupic.core`. This relationship is defined in [NuPIC's Dependency on nupic.core](NuPIC's-Dependency-on-nupic.core)


## Questions?

First, please see our [Build and Installation FAQ](Build-and-Installation-FAQ). If that fails, please email the [mailing list](#the-nupic-discuss-mailing-list).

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