I try to install NuPIC on Ubuntu 13.04 . there is it !

## First: 
Git clone NuPIC , if you don't have Git ,install it:

    $ sudo apt-get install git

and clone NuPIC:

    git clone https://github.com/numenta/nupic.git /PATH/ 
    ## /PATH/ is any path you want,look like /opt/nupic

## Second:
Change the .bashrc file add this :
 
     # Installation path
     export NTA=$HOME/nta/eng
     # Target source/repo path. Defaults to $PWD
     # Don't forget change the /PATH/
     export NUPIC=/PATH/
     # Convenience variable for temporary build files
     export BUILDDIR=/tmp/ntabuild
     # Number of jobs to run in parallel (optional)
     export MK_JOBS=3

     # Set up the rest of the necessary env variables. Must be done after
     # setting $NTA.
     source $NUPIC/env.sh

Don't forget change the /PATH/ on the code .

Install **freetype**: [http://www.freetype.org/download.html](http://www.freetype.org/download.html)
## Third
Install pip:

    $ sudo apt-get install python-pip

and run:

    cd /PATH/   ##Don't forget change /PATH/
    pip install -r external/common/requirements.txt

## Fourth
Install the missing packages

    $ sudo apt-get update
    $ sudo apt-get install libtool automake libcurl4-openssl-dev

And Bulid NuPIC:

    $NUPIC/build.sh

In the end ,you can test your NuPIC ! 
***
(PS:sorry about my english!) By ILYG