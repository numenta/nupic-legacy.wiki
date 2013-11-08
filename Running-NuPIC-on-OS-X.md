1. Ensure you have Python **2.6**
2. Install _brew_ (https://github.com/mxcl/homebrew)
3. Then run steps:
   1. `brew update`
   2. `brew install autoconf automake libtool`
   3. `brew link autoconf automake libtool`

We added support for Clang, so the following is no longer necessary. Further more, GCC 4.2 is way too old and will cause problems, go for supported gcc>=4.6 if needed. 

4. If you were relying on Xcode for installing gcc, you may discover that the most recent versions of Xcode install clang instead of gcc. In that case, here is an example of how to install gcc:
   1. `brew install apple-gcc42`
   2. You may then need to define the following environment variables in your .bashrc to override clang:
      1. `export CC=/usr/local/bin/gcc-4.2`
      2. `export CXX=/usr/local/bin/g++-4.2`

Now run $NUPIC/build.sh

## XCode project support

There's an effort to enable building as an XCode project.
TODO: Convert email thread below into this wiki page

http://lists.numenta.org/pipermail/nupic_lists.numenta.org/2013-August/000789.html 