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
