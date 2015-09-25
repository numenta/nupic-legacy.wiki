Numenta Developer Setup
=======================

This document outlines the base Python and C++ development setup suitable for 
NuPIC, and related projects.  Before you begin, make sure the following 
applies to you:

1. You have a C++ compiler installed.  For Numenta employees working on a local
  development machine, this will come in the form of a recent version of Xcode.
  See https://developer.apple.com/xcode/ for details.
2. Use the native Python in OS X.  Do not be tempted to use Homebrew, or other third-party Python distributions.
3. You have git installed
4. You have a recent git clone of https://github.com/numenta/nupic.core and 
  https://github.com/numenta/nupic

NuPIC, a Python package, depends on nupic.bindings, also a Python package 
which, in turn, depends on nupic.core, a c++ library.  This document will 
prepare you for building and installing nupic.core, nupic.bindings, and nupic, 
in that order, in a manner that is suitable for active development.

Environment
-----------

Create a `local` directory in your `$HOME`:

```
mkdir -p ${HOME}/local
```

Append the following to `${HOME}/.bash_profile`:

```
export PATH=${HOME}/local:${PATH}
export PYTHONPATH=${HOME}/local/lib/python2.7/site-packages:${PYTHONPATH}
export DYLD_LIBRARY_PATH=${HOME}/local/lib:${DYLD_LIBRARY_PATH}
export MANPATH=${HOME}/local/man
```

nupic.core
----------

`nupic.core` is a c++11 library that includes some optimized, and 
standalone, implementations of algorithms in HTM theory. We use CMake and make 
to build `nupic.core`; this requires you have [Cap'n Proto](https://capnproto.org/install.html) installed:

```
cd <nupic.core directory>
pip install -r bindings/py/requirements.txt --install-option="--prefix=${HOME}/local"
rm –rf build (if exists)
mkdir -p build/scripts
cd build/scripts
cmake ../../src -DCMAKE_INSTALL_PREFIX=${HOME}/local
make -j6 install
cd ../../bindings/py
ARCHFLAGS=\"-arch x86_64\" python setup.py develop --nupic-core-dir=${HOME}/local --prefix=${HOME}/local
```

At this point, the `nupic.core` library is installed at `${HOME}/local`, as is `nupic.bindings`, which implements the python bindings necessary to use `nupic.core` in the `nupic` python project.

A few salient points from the above command(s):

- `ARCHFLAGS=\"-arch x86_64\"` sets the `ARCHFLAGS` environment variable to 
  "-arch x86_64".  This is required by setup.py on OS X.
- `python setup.py develop` installs `nupic.bindings` in development mode.  
- `--nupic-core-dir=${HOME}/local` is a required argument to setup.py which
  specifies the location of your `nupic.core` installation.
- `--prefix=${HOME}/local` is an optional argument that instructs python on
  the location in which the `nupic.bindings` python package will be installed.

Re-run the above commands any time you make changes to `nupic.bindings` or `nupic.core`.

#### Git Tip

By now, you should have cloned `nupic.core` from 
https://github.com/numenta/nupic.core.  In which case, git has assigned the 
name "origin" to the remote git url "https://github.com/numenta/nupic.core", 
and "master" is the default branch.  At Numenta, we use a pull-request model to
review, and accept changes and require all work to be done in personal forks of 
the main repository.  If you haven't already, "fork" the main `nupic.core` 
repository by visiting https://github.com/numenta/nupic.core in a browser and 
click on the "Fork" button at top right and select your own account.  We'll 
re-assign "origin" to your fork, and created a new "upstream" remote url to 
point to the shared `nupic.core` repository.  In the snippet below, replace 
`<GITHUB USERNAME>` with your own github username, and copy-and-paste into a 
terminal session.

```
git remote set-url origin https://github.com/<GITHUB USERNAME>/nupic.core.git
git remote add upstream https://github.com/numenta/nupic.core.git
```

To create and check out a new feature branch, starting with an up-to-date 
version, use a concise, but descriptive branch name, in place of 
`<FEATURE BRANCH NAME>` to describe the specific task you're working on below:

```
git fetch upstream
git checkout -b <FEATURE BRANCH NAME> upstream/master
```

At any time, to sync your _local_ repository with the main repository, you 
will then issue the following git command:

```
git pull upstream master
```

It's important to regularly pull in changes from upstream so that your feature
branch does not get too far out of sync with master. 

nupic
-----

The source code for `nupic`, the python package, is maintained in a different
repository.  You will need to clone https://github.com/numenta/nupic if you 
haven't already.  The installation for nupic is much more straight-forward
compared to `nupic.core` and `nupic.bindings`.  From within the nupic 
repository:

```
python setup.py develop --prefix=${HOME}/local
```

This will pull in any remaining python Python dependencies and install them to 
`${HOME}/local`.  You will have already installed `nupic.bindings`, so that 
step will be skipped implicitly during setup.  As with `nupic.bindings`, the 
`--prefix=${HOME}/local` argument installs `nupic` into `${HOME}/local`, but 
use of `python setup.py develop` allows you to continue to make changes 
directly within the `nupic` repository checkout.

#### Git Tip

Following the `nupic.core` example above, you should set up a similar "origin"
and "upstream" scheme for your remote repositories:

```
git remote set-url origin https://github.com/<GITHUB USERNAME>/nupic.git
git remote add upstream https://github.com/numenta/nupic.git
```

Dependencies
------------

As you might have gathered by now, there's a complex, interdependent chain of
dependencies between `nupic.core`, `nupic.bindings`, and `nupic`.  Changes in
one may cascade into others.  For example, the relationship between 
`nupic.bindings` and `nupic.core` require that you re-install `nupic.bindings`
when `nupic.core` changes so that the right library versions are linked into 
the final binaries.  The relationship between `nupic` and `nupic.bindings` are
such that the version that nupic depends on is specified via semantic version
in `external/common/requirements.txt` AND at the commit-sha level in 
`.nupic_modules`.  If you pull in changes to `nupic` and either of those files
change, then you will need to make your `nupic.core` and `nupic.bindings` 
versions match.  There are a number of ways to do this, and which one you use 
may differ according to circumstances.  To reset your `nupic.core` repository 
to a specific commit sha, discarding any pending and uncommitted changes,
 `cd` into your local clone and issue the following command, replacing 
 `<COMMIT SHA>` with the applicable commit sha from `.nupic_modules`:

```
git fetch upstream
git reset --hard <COMMIT SHA>
```

It is encouraged that you be familiar with git, and particularly with the
`git checkout`, `git reset`, and `git merge` commands.  If you have any 
questions, please don't hesitate to ask!  Git can be tricky and non-obvious at
times, but is very powerful and a confident mastery of it can dramatically 
improve your productivity.

An Alternative Approach to `--prefix`
-------------------------------------

In the examples above, we use `--prefix` to specify a custom installation 
location for python projects.  Another common approach is to use `--user` 
instead.  Use of `--user` implies that a specific, pre-determined location
in your `${HOME}` is used.  At the time of writing, this location is 
`${HOME}/Library/Python/2.7/lib/python/site-packages`.  In order to use such
a technique, you may need to add that value to your `PYTHONPATH` environment
variable.

Some Helpful Scripts to Install Everything Related to NuPIC
-----------------------------------------------------------

The below scripts are derived from the commands earlier in this document.
Copy-and-paste the contents into the applicable files at a location of your 
choosing.  You may need to adjust some of the path names to reflect your own 
environment.  Ultimately, you should do what is best for your workflow, but 
the following should form the basis for your installation scripts.  For 
example, the examples below assume that the repositories have been cloned into 
`${HOME}/nta`.  You will also need to turn on the executable flag on the file 
using `chmod +x <FILENAME>`.

`build-nupic-core.sh`:

```
#!/bin/bash
pushd ${HOME}/nta/nupic.core
pip install -r bindings/py/requirements.txt --install-option="--prefix=${HOME}/local"
mkdir -p build/scripts
cd build/scripts
cmake ../../src -DCMAKE_INSTALL_PREFIX=${HOME}/local
make -j6 install
popd
```

`build-nupic-bindings.sh`:

```
#!/bin/bash
pushd ${HOME}/nta/nupic.core/bindings/py
ARCHFLAGS=\"-arch x86_64\" python setup.py develop --nupic-core-dir=${HOME}/local --prefix=${HOME}/local
popd
```

`build-nupic.sh`:

```
#!/bin/bash
pushd ${HOME}/nta/nupic
python setup.py develop --prefix=${HOME}/local
popd
```

FAQ
---

Q: _What should you do if you make changes to nupic files?_

A: Nothing.

***

Q: _What should do you when you update nupic or switch to a different SHA of nupic?_  

A: Answer: also need to update nupic.core according to dependencies file! Best to do a clean build.

***

Q: _What should you do when you update nupic.core or make any changes to it?_

A: Rebuild everything, including bindings.

***

Q: _How can you do a completely clean build of nupic and nupic.core?_

A: Remove appropriate files from home/local, git clean –fdx, rebuild.

***

Q: _I'm in trouble with dependencies, etc. What should I do?_

A: remove $HOME/local and start over with a clean build. Or something like that

***

Q: _When should you do "sudo" when installing one of our Python packages?_

A: Never!!