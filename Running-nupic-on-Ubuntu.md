# Installation

***

## Mint 15 64 Bit Distribution

* Install dependencies

`sudo apt-get install python-dev build-essential libtool automake libssl-dev libfreetype6-dev libpng-dev`

* Set up virtualenv (its best to run it in a clean python environment)

`virtualenv --python=/usr/bin/python2.7 --distribute --no-site-packages py27`

`source py27/bin/activate`

`source env.sh`

* Pull Git repo and Build

`./build.sh`

* Run tests to confirm successful build

`./run_tests.sh`

***

### Notes
* Make sure you clone the repo in directory where sudo is not needed.