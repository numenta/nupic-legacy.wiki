[Back to Main FAQ](FAQ)

If these FAQ do not address your build/installation problem, please email the [nupic-discuss](http://lists.numenta.org/mailman/listinfo/nupic_lists.numenta.org) list for additional help. 

- [permissions errors on installation](#permissions-errors-on-installation)
- [missing `Python.h` file](#missing-pythonh-file)
- [clang: error: invalid deployment target](#clang-error-invalid-deployment-target)
- [`python setup.py develop` fails because of missing capnp include](#python-setuppy-develop-fails-because-of-missing-capnp-include)
- [RegionTest failure](#regiontest-failure)
- [$NTA cannot be the same as $NUPIC](#nta-cannot-be-the-same-as-nupic)
- [Build failure - cannot find glibtoolize](#build-failure---cannot-find-glibtoolize)
- [cmake: command not found](#cmake-command-not-found)
- [undeclared identifier 'FT_GLYPH_BBOX_SUBPIXELS'](#undeclared-identifier-ft_glyph_bbox_subpixels)

* * *

### permissions errors on installation

Try running the python installation command with the `--user` option. Alternatively, run with `sudo` (not recommended). 

### missing `Python.h` file

You must install Python 2.7 development headers. This will be different depending on your environment. 

- [OS X](http://docs.python-guide.org/en/latest/starting/install/osx/)
- Ubuntu: `sudo apt-get python-dev`
- Debian: `sudo yum install python-dev`

### `clang: error: invalid deployment target`

Try: `export MACOSX_DEPLOYMENT_TARGET=10.10`. See <https://github.com/numenta/nupic/issues/2061>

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

### undeclared identifier 'FT_GLYPH_BBOX_SUBPIXELS'

If you see this error during a build:

```
/System/Library/Frameworks/Python.framework/Versions/2.7/include/python2.7/object.h:116:56: note: expanded from macro 'Py_SIZE'
#define Py_SIZE(ob)             (((PyVarObject*)(ob))->ob_size)
                                ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~
_imagingft.c:237:34: error: use of undeclared identifier 'FT_GLYPH_BBOX_SUBPIXELS'
...
error: command 'cc' failed with exit status 1
```

You might have a [FreeType](www.freetype.org) installation on your system that needs to be updated or uninstalled. 