> [Back to Main FAQ](FAQ)

If these FAQ do not address your build/installation problem, please email the [nupic-discuss](http://lists.numenta.org/mailman/listinfo/nupic_lists.numenta.org) list for additional help. 

- [permissions errors on installation](#permissions-errors-on-installation)
- [missing `Python.h` file](#missing-pythonh-file)
- [`python setup.py develop` fails because of missing capnp include](#python-setuppy-develop-fails-because-of-missing-capnp-include)
- [RegionTest failure](#regiontest-failure)
- [$NTA cannot be the same as $NUPIC](#nta-cannot-be-the-same-as-nupic)
- [Build failure - cannot find glibtoolize](#build-failure---cannot-find-glibtoolize)
- [cmake: command not found](cmake-command-not-found)

* * *

### permissions errors on installation

Try running the python installation command with the `--user` option. Alternatively, run with `sudo` (not recommended). 

### missing `Python.h` file

You must install Python 2.7 development headers. This will be different depending on your environment. 

- [OS X](http://docs.python-guide.org/en/latest/starting/install/osx/)
- Ubuntu: `sudo apt-get python-dev`
- Debian: `sudo yum install python-dev`

### `python setup.py develop` fails because of missing capnp include

See <https://github.com/numenta/nupic/issues/1719>.

### RegionTest failure

Build error:

    FAILED: RegionTest
    MSG: Could not get valid spec for Region: py.TestNode

Solution:

This happens when there's a problem in linking the right version of python during build.  If you know where `libpython2.7.so` is, you can explicitly specify the location by adding the following command-line argument to the call to cmake:

    -DPYTHON_LIBRARY=<path to libpython2.7.so>

You may need to `apt-get install python-devel` or whatever the right ubuntu package is for the python development libs.

### $NTA cannot be the same as $NUPIC

Build error:
```
CMake Error at CMakeLists.txt:181 (message):
  $NTA environment variable cannot be the same as the $NUPIC environment
  variable!
```

Solution: unset the `$NTA` variable.

    export NTA=

If you have a `.bashrc` or `.bash_profile` script that is setting `$NTA`, edit it and remove that export.

### Build failure - cannot find glibtoolize

Make sure libtoolize is installed. On OS X, install [homebrew](http://brew.sh/) if you don't have it, then run `brew install libtool`.

### cmake: command not found

Install `cmake`.