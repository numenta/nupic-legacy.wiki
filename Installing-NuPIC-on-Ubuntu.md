> This was tested on a fresh [Precise Pangolin](http://releases.ubuntu.com/precise/) 64bit install. It assumes you have nothing except what was installed along with the Ubuntu ISO.

## Update `apt-get`

    sudo apt-get update
    sudo apt-get upgrade # optional

## Install required packages

These may already be installed, depending on your system.

    sudo apt-get install git python-dev python-pip automake libtool libssl-dev g++ cmake mysql-server

- `git`: for cloning the NuPIC repository
- `python-dev`: to get Python headers for compiling C++ with SWIG
- `python-pip`: for python package installation of required NuPIC python dependencies
- `automake`: for C++ build
- `libtool`: GNU tool for creating portable compiled binaries
- `libssl-dev`: encryption libraries
- `g++`: GNU C++ compiler
- `cmake`: cross-platform, open-source make system

## Clone the NuPIC repo

Change to the directory where you want to keep the nupic repo:

    git clone https://github.com/numenta/nupic.git

This will create a `nupic` directory containing the NuPIC source code in the current directory.

## Set the NUPIC environment variable

    export NUPIC=$PWD/nupic

## Use Pip to install required Python modules

    pip install --user -r $NUPIC/external/common/requirements.txt

This command might fail on some systems, because pip will attempt to uninstall packages that are currently installed at the system level. One workaround to this is to use [virtualenv](http://www.virtualenv.org/). Another is to manually uninstall those libraries and let pip install the version needed for NuPIC. If you know you have python packages installed, and you do **not** want to alter the versions of those packages, the virtualenv route is recommended. Instructions for using virtualenv are out of scope for this tutorial.

If you want to manually remove system python packages, you can usually do so pretty easily. Here is an example. If you have `dateutil` already installed on your system, pip will attempt to uninstall it from `/usr/lib/python2.7/dist-packages/dateutil` (or wherever it is installed on your system). This will fail because pip was not executed with `sudo` (you don't want to do this). You'll see a permissions error regarding the path the pip cannot remove. This package can be easily removed so the installation process can continue.

    sudo apt-get remove python-dateutil

After you've removed the package, run `pip install --user -r $NUPIC/external/common/requirements.txt` again. Repeat this procedure for any other system packages the block installation.

> Using `--user` with `pip install ...` will install to an area local to the user, usually `$HOME/.local` This should mean there are no permission problems. 

You can now build and test NuPIC by following the remaining instructions from the [README](https://github.com/numenta/nupic#installing-nupic). 