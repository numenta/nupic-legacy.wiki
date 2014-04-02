> This was tested on a fresh [Precise Pangolin](http://releases.ubuntu.com/precise/) 64bit install. It assumes you have nothing except what was installed along with the Ubuntu ISO.

## Update `apt-get`

    sudo apt-get update
    sudo apt-get upgrade # optional

## Install required packages

These may already be installed, depending on your system.

    sudo apt-get install git python-dev python-pip automake libtool libssl-dev g++

- `git`: for cloning the NuPIC repository
- `python-dev`: to get Python headers for compiling C++ with SWIG
- `python-pip`: for python package installation of required NuPIC python dependencies
- `automake`: for C++ build
- `libtool`: GNU tool for creating portable compiled binaries
- `libssl-dev`: encryption libraries
- `g++`: GNU C++ compiler

## Clone the NuPIC repo

    git clone https://github.com/numenta/nupic.git

This will create a `nupic` directory containing the NuPIC source code.

## Set up your `.bashrc`

Add the following lines to your `.bashrc`. You only need to do this once. 

    export NTA=${HOME}/nta/eng
    export NUPIC=${HOME}/nupic
    export BUILDDIR=/tmp/ntabuild
    export MK_JOBS=3
    source ${NUPIC}/env.sh

Now `source` it:

    source ~/.bashrc

Some explanation of the lines we added to `.bashrc`:

- `NTA`: binaries end up here
- `NUPIC`: NuPIC checkout location
- `BUILDDIR`: temporary location for build files
- `MK_JOBS`: optional number of jobs to run during build process (rule of thumb is number of cores available plus one)

## Use Pip to install required Python modules

    pip install --user -r $NUPIC/external/common/requirements.txt

This command might fail on some systems, because pip will attempt to uninstall packages that are currently installed at the system level. One workaround to this is to use [virtualenv](http://www.virtualenv.org/). Another is to manually uninstall those libraries and let pip install the version needed for NuPIC. If you know you have python packages installed, and you do **not** want to alter the versions of those packages, the virtualenv route is recommended. Instructions for using virtualenv are out of scope for this tutorial.

If you want to manually remove system python packages, you can usually do so pretty easily. Here is an example. If you have `dateutil` already installed on your system, pip will attempt to uninstall it from `/usr/lib/python2.7/dist-packages/dateutil` (or wherever it is installed on your system). This will fail because pip was not executed with `sudo` (you don't want to do this). You'll see a permissions error regarding the path the pip cannot remove. This package can be easily removed so the installation process can continue.

    sudo apt-get remove python-dateutil

After you've removed the package, run `pip install --user -r $NUPIC/external/common/requirements.txt` again. Repeat this procedure for any other system packages the block installation.

## Compile NuPIC

From your checkout:

    mkdir -p builds/scripts
    cd build/scripts
    cmake ../..
    make -j3

The GNU compiler is very strict, so you'll see a lot of warnings in the stdout from the command. But in the end, all output will be written to `$BUILDDIR/stdout.txt`, and the last line of the output should be:

    Build successful.

## Run C++ tests

Now that the C++ and tests are compiled, you can run C++ tests. The `htmtest` runs a simple test against the Network API.

    $NTA/bin/htmtest

This test should end with: 

    -- ALL TESTS PASSED --

The `testeverything` program has all C++ tests bundled, and will run them all.

    $NTA/bin/testeverything

It should end with a test report to the screen that shows a 100% success rate.

## Run Python tests

    cd $NUPIC
    ./run_tests.sh 

These take longer to run. They should end a report of 0 failing tests.