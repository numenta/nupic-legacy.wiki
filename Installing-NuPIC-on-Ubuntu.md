* * *

> Work in Progress

* * *

## Update `apt-get`

    sudo apt-get update

## Install required packages

    sudo apt-get install git python-dev python-pip automake libtool libssl-dev g++

- `git`: for cloning the NuPIC repository
- `python-dev`: python development tools
- `python-pip`: for python package installation of required NuPIC python dependencies
- `automake`: for C++ build
- `libtool`: GNU tool for creating portable compiled binaries
- `libssl-dev`: encryption libraries
- `g++`: GNU C++ compiler

## Clone the NuPIC repo

    git clone https://github.com/numenta/nupic.git

This will create a `nupic` directory containing the NuPIC source code.

## Set up your `.bashrc`

    echo "
    export NTA=${HOME}/nta/eng
    export NUPIC=${HOME}/nupic
    export BUILDDIR=/tmp/ntabuild
    export MK_JOBS=3
    source ${NUPIC}/env.sh" >> ~/.bashrc
    source ~/.bashrc 

- `NTA`: binaries end up here
- `NUPIC`: NuPIC checkout location
- `BUILDDIR`: temporary location for build files
- `MK_JOBS`: optional number of jobs to run during build process

## Use Pip to install required Python modules

    pip install --user -r $NUPIC/external/common/requirements.txt

This command might fail on some systems, because pip will attempt to uninstall packages that are currently installed at the system level. One workaround to this is to use [virtualenv](http://www.virtualenv.org/). Another is to manually uninstall those libraries and let pip install the version needed for NuPIC. If you know you have python packages installed, and you do **not** want to alter the versions of those packages, the virtualenv route is recommended. Instructions for using virtualenv are out of scope for this tutorial.

If you want to manually remove system python packages, you can usually do so pretty easily. Here is an example. If you have `dateutils` already installed on your system, pip will attempt to uninstall it from `/usr/lib/python2.7/dist-packages/dateutils` (or wherever it is installed on your system). This will fail because pip was not executed with `sudo` (you don't want to do this). You'll see a permissions error regarding the path the pip cannot remove. This package can be easily removed so the installation process can continue.

    sudo rm -f /usr/lib/python2.7/dist-packages/dateutils /usr/lib/python2.7/dist-packages/dateutils
    sudo rm -f /usr/lib/python2.7/dist-packages/dateutils /usr/lib/python2.7/dist-packages/python_dateutils-1.5.egg-info

This is just an example. Some trial-and-error may be needed before you remove all traces of the offending package. After you've removed the package, run `pip install --user -r $NUPIC/external/common/requirements.txt` again. Repeat this procedure for any other system packages the block installation.

## Compile NuPIC

    $NUPIC/build.sh

## Run C++ tests

    cd $NUPIC
    $NTA/bin/htmtest
    $NTA/bin/testeverything

## Run Python tests

    ./run_tests.sh 



* * *

> Old Version (soon gone)

* * *

This was tested on a fresh [Precise Pangolin](http://releases.ubuntu.com/precise/) 64bit install. It assumes you have nothing except what was installed along with the Ubuntu ISO.

## Install Git

    sudo apt-get install git

## Clone NuPIC and NuPIC-Linux64

We're going to clone NuPIC into `$HOME/nupic` and NuPIC-Linux64 into `$HOME/nupic-linux64`, but you can put them wherever you wish. Just adjust the paths used in further instructions.

    git clone git@github.com:numenta/nupic.git
    git clone git@github.com:numenta/nupic-linux64.git

## Install Require System Dependencies

You'll need the following packages, which are easily installed with `apt-get`:

- python-pip
- python-dev
- python-numpy
- libtool
- automake
- g++

You can install them all in one command:

    sudo apt-get install python-pip python-dev python-numpy libtool automake g++

Add the following to your `.bashrc`:

     # Installation path
     export NTA=$HOME/nta/eng
     # Target source/repo path. Defaults to $PWD
     export NUPIC=$HOME/nupic
     # Convenience variable for temporary build files
     export BUILDDIR=/tmp/ntabuild
     # Number of jobs to run in parallel (optional)
     export MK_JOBS=3

     # Set up the rest of the necessary env variables. Must be done after
     # setting $NTA.
     source $NUPIC/env.sh

Don't forget to `source ~/.bashrc`.

## Build NuPIC

    $NUPIC/build.sh

This could take while.

## Prosper!
