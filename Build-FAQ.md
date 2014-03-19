## RegionTest failure

Build error:

    FAILED: RegionTest
    MSG: Could not get valid spec for Region: py.TestNode

Solution:

This happens when there's a problem in linking the right version of python during build.  If you know where `libpython2.7.so` is, you can explicitly specify the location by adding the following command-line argument to the call to cmake:

    -DPYTHON_LIBRARY=<path to libpython2.7.so>

You may need to `apt-get install python-devel` or whatever the right ubuntu package is for the python development libs.