### [NuPIC Help Forum](https://discourse.numenta.org/c/nupic)

> In addition to other interesting subjects, [HTM Forum](https://discourse.numenta.org) contains a subcategory for [NuPIC Installation Help](https://discourse.numenta.org/c/nupic).
* * *

# Contents
- [Currently Supported Platforms](#currently-supported-platforms)
- [Video Installation Guides](#video-installation-guides)
- [Installation from Source Code](#installation-from-source-code)
  - [Compile Dependencies](#compile-dependencies)
  - [Code Setup](#code-setup)
    - [Ready-Only](#read-only)
    - [For Potential Contributors](#for-potential-contributors)
  - [Compiling](#compiling)
    - [Video Compilation Guides](#video-compilation-guides)
    - [NuPIC](#nupic)
    - [NuPIC Core and nupic.bindings](#nupic-core-and-nupicbindings)
    - [Running Tests](#running-tests)
- [Platform-Specific Build Instructions](#platform-specific-build-instructions)
- [Using an IDE](#using-an-ide)
- [Relationship with `nupic.core`](#relationship-with-nupiccore)
- [Questions](#questions)

* * *

## Currently Supported Platforms:

 * 64-bit Linux
 * 64-bit Windows
 * Mac OS X
 * [Docker](Install-NuPIC-using-Docker)

## Video Installation Guides

For binary installations (not from source code), please see the [NuPIC README](https://github.com/numenta/nupic/blob/master/README.md) instructions, or watch these videos:

[![Installing NuPIC on OS X](http://img.youtube.com/vi/6OPTMDO17XI/hqdefault.jpg)](https://www.youtube.com/watch?v=6OPTMDO17XI)

[![Installing NuPIC on Ubuntu 15](http://img.youtube.com/vi/rN-57iBvcT4/hqdefault.jpg)](https://www.youtube.com/watch?v=rN-57iBvcT4)

If you have any problems with binary installation, you may need to [compile manually](#installation-from-source-code).

## Installation from Source Code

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

#### For Potential Contributors

If you think you might contribute code back to NuPIC, follow the instructions below.

* Create a [Github account](https://github.com/) if you don't have one already.
* Install [git](http://git-scm.com/). Learn more about git [here](https://www.atlassian.com/git/tutorials/).
* [Generate a key pair](https://help.github.com/articles/generating-ssh-keys) for Github
* Follow the [Github instructions](https://help.github.com/articles/fork-a-repo) to fork and clone the repository and set up an upstream remote.
* Clone your fork of `nupic` into your file system.

You may also find the [Numenta Developer Setup](Numenta-Developer-Setup) useful, although this is primarily an internal Numenta engineering reference.

### Compiling

NuPIC is a pure python project, and NuPIC Core is a C++ project with SWiG Python bindings that generates the `nupic.bindings` python extension.

#### NuPIC

**NOTE:** NuPIC depends on a specific version of `nupic.bindings` from PyPi, which may differ from the version you downloaded from the NuPIC Core repository. For this reason, you will need to uninstall `nupic.bindings` that was installed with `nupic`, followed by build/installation from source of `nupic.bindings`.

To avoid installation conflicts, you will first need to uninstall `nupic` and `nupic.bindings` from your system, in case you had any of them installed

```
    pip uninstall nupic
    pip uninstall nupic.bindings
```

You may need to repeat the above until `pip` informs you that the package couldn't be found.

Move into the NuPIC installation directory and run the following command to build and install NuPIC onto your system:

```
    cd $NUPIC
    python setup.py install
    pip uninstall nupic.bindings
```

If you get a gcc exit code 1, you may consider running this instead:

     [sudo] CC=clang CXX=clang++ python setup.py install --user

If you are installing on Mac OS X, you should add the instruction `ARCHFLAGS="-arch x86_64"` before the python call:

    ARCHFLAGS="-arch x86_64" python setup.py install

Alternatively, you can use the `develop` command to link to Python source code in place. This is useful if you are changing NuPIC Python code because you don't need to recompile between changes.

    python setup.py develop

> _Note_: If you get a "permission denied" error when using the setup commands above, you may add the `--user` flag to install to a location in your home directory, which should resolve any permissions issues. Doing this, you may need to add this location to your PATH and PYTHONPATH. Alternatively, you can run this with `sudo` (not recommended).

Calling `python setup.py develop` will cause the installation of the latest stable release of `nupic.bindings`. If you are a developer trying to run nupic code against an older (or newer) version of `nupic.bindings` that what is declared in the `requirements.txt` file, you must re-install `nupic.bindings` from source manually to override the explicit version. You can do this easily by moving into the nupic.core checkout directory and re-running `python setup.py develop|install` there, which will install the version associated with the build `nupic.core` package there. [View the `nupic.core` README for compilation instructions](https://github.com/numenta/nupic.core).

Once it is installed, you can import NuPIC library to your python script using:

    import nupic

For examples, tutorials, and screencasts about using NuPIC, see the [Using NuPIC](https://github.com/numenta/nupic/wiki/Using-NuPIC) wiki page.

#### NuPIC Core and nupic.bindings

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


## Relationship with `nupic.core`

The `nupic` repo is directly dependent on `nupic.core`. This relationship is defined in [NuPIC's Dependency on nupic.core](NuPIC's-Dependency-on-nupic.core)


## Questions?

First, please see our [Build and Installation FAQ](Build-and-Installation-FAQ). If that fails, please create a topic in [NuPIC Installation Help Forum](https://discourse.numenta.org/c/nupic/installation-help) describing the problem you are having. 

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