> This was tested on [Ubuntu 12.04.5](http://releases.ubuntu.com/precise/) for both **32bit** and **64bit**. It assumes you have nothing except what was installed along with the Ubuntu ISO.  However, since the creation of this document, there have been changes to the nupic build configuration that invalidates these instructions for 32-bit systems. See [Installing NuPIC on Ubuntu 32bit](Installing-NuPIC-on-Ubuntu-32bit) for more information on 32 bit install.

## Update `apt-get`

    sudo apt-get update
    sudo apt-get upgrade # optional

## Install required packages

These may already be installed, depending on your system.

    sudo apt-get install git python-dev python-pip automake libtool libssl-dev g++ cmake mysql-server libpcre3-dev

> **NOTE**: During this installation, you may be prompted to enter a MySQL password for the `root` user. If you provide your own root password, you will need to [update your MySQL settings in the NuPIC configuration file](MySQL-Settings). 

- `git`: for cloning the NuPIC repository
- `python-dev`: to get Python headers for compiling C++ with SWIG
- `python-pip`: for python package installation of required NuPIC python dependencies
- `automake`: for C++ build
- `libtool`: GNU tool for creating portable compiled binaries
- `libssl-dev`: encryption libraries
- `g++`: GNU C++ compiler
- `cmake`: cross-platform, open-source make system
- `mysql-server`: Used for swarming
- `libpcre3-dev`: Perl Compatible Regular Expressions development library (for SWIG compilation below, only required for 32b systems)

### Install GCC 4.7+

`gcc4.7` or higher is required for C++11. You may do this however you like. But here are some instructions for one way of doing it.

1. `sudo add-apt-repository ppa:ubuntu-toolchain-r/test`
2. `sudo apt-get update`
3. `sudo apt-get install gcc-4.7 g++-4.7`
4. `sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.6 60 --slave /usr/bin/g++ g++ /usr/bin/g++-4.6`
5. `sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.7 40 --slave /usr/bin/g++ g++ /usr/bin/g++-4.7`
6. `sudo update-alternatives --config gcc` (Choose the option for the new 4.7 compiler)

### Install SWIG (32 Bit Only!)

You do NOT have to do this if you are on a 64 bit system. 

1. Download [SWIG 3.0.2 or greater](http://sourceforge.net/projects/swig/files/latest/download?source=files)
2. Extract the `swig-3.0.2.tar.gz` file somewhere
3. `cd` into the `swig-3.0.2` directory
4. `./configure`
5. `make`
6. `sudo make install`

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

## Build NuPIC

### 32 Bit:

32 Bit systems must have SWIG installed manually, so the extra option allows you to pass in the `swig` executable to the build. 

    python setup.py install --cmake_options="-DSWIG_EXECUTABLE=`which swig`" --user

### 64 Bit:

    python setup.py install --user

# Troubleshooting

If you have problems with the `python setup.py install` command, try cleaning out your local checkout by running `git clean -dfx`. WARNING: This will clear out any local files that are not controlled by git. 