# NuPIC Binary Wheel Installation Test

The complete binary testing package can be downloaded at <https://dl.dropboxusercontent.com/u/22292/nupic-wheel-test.zip>. It contains this README, which can also be found at <https://github.com/numenta/nupic/wiki/NuPIC-Linux-Binary-Installation-Test>.

Thanks for helping us test NuPIC binary installations on Linux. Please follow the instructions below to test the NuPIC wheel. 

> **NOTE**: This will **NOT** work on OS X or 32bit Linux.

If you have any problems with any of the steps below, I'd greatly appreciate it if you reported it to the [nupic-discuss](http://lists.numenta.org/mailman/listinfo/nupic_lists.numenta.org) mailing list with the subject "wheel installation problem (linux)" (or just email me at <matt@numenta.org>. Please include the command that failed, and the entire console output (if it is very long, use <http://pastebin.com> to dump the output). 

## Installation Instructions

### Dependencies

- Python 2.7
- Pip 1.5
- G++ 4.8 ([we are working on removing this dependency](https://github.com/numenta/nupic/pull/1656))

### Clean up existing NuPIC installations

Make sure you don't have any existing installations by running the command below. You should run this command several times (until you get a message that nupic cannot be found), because there are cases where you might have NuPIC installed into different locations. 

    pip uninstall nupic -y

Now unset NuPIC-related environment variables.

    unset NUPIC
    unset NTA_CONF_PATH

### Install [wheel](http://pythonwheels.com)

It's preferred to use the `--user` option:

    pip install wheel --user

or

    sudo pip install wheel

#### Updating pip

You might need to upgrade your pip version to use wheel. The best version is 1.5.X (I use 1.5.6). How you get pip 1.5.X on your system depends on your Linux distribution. The following commands worked on Ubuntu:

    sudo apt-get install python-pip python-dev build-essential
    sudo pip install --upgrade pip==1.5.6

### Install NuPIC wheel

It's preferred to use the `--user` option:

    pip install nupic --use-wheel --user

or

    sudo pip install nupic --use-wheel

This will download and install the latest NuPIC wheel from [pypi](https://pypi.python.org/pypi/nupic) (as of this writing, that is [0.0.9](https://pypi.python.org/pypi/nupic/0.0.9)).

### Test installation

In this folder, you'll find a script called `hotgym.py`. Please run this script from wherever you unpacked it. If you have cloned the NuPIC git repository locally, make sure you are **NOT** within the repo directory (or else it might run from local NuPIC source files).

    python hotgym.py

If the installation is working, you should see the following output:

    INFO:__main__:After 100 records, 1-step altMAPE=29.980111
    INFO:__main__:After 200 records, 1-step altMAPE=19.919679
    INFO:__main__:After 300 records, 1-step altMAPE=18.087151
    INFO:__main__:After 400 records, 1-step altMAPE=16.899785
    INFO:__main__:After 500 records, 1-step altMAPE=15.714829
    INFO:__main__:After 600 records, 1-step altMAPE=15.139404
    INFO:__main__:After 700 records, 1-step altMAPE=14.602392
    INFO:__main__:After 800 records, 1-step altMAPE=14.173828
    INFO:__main__:After 900 records, 1-step altMAPE=13.893427
    INFO:__main__:After 1000 records, 1-step altMAPE=13.497631

If you get an error similar to:

    ImportError: /usr/lib/x86_64-linux-gnu/libstdc++.so.6: version `GLIBCXX_3.4.18' not found (required by /home/matt/.local/lib/python2.7/site-packages/nupic/bindings/_math.so)

That means you need to update to a gcc compiler that supports C++11 ([we are working on a fix for this](https://github.com/numenta/nupic/pull/1656)). Instructions for this are different for different linux flavors. For Ubuntu:

    sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
    sudo apt-get -qq update
    sudo apt-get -qq install g++-4.8

If you get any other errors, please report them to the list. 

## Thanks!

Matt Taylor (@rhyolight)