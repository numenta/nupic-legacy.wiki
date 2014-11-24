The NuPIC CMake-based build system depends on binary files created from the [nupic.core](https://github.com/numenta/nupic.core) repository for the core c++ implementation.  To track changes between the two repositories, a configuration file at [`.nupic_modules`](https://github.com/numenta/nupic/blob/master/.nupic_modules) in the NuPIC project root specifies the remote repository and commit SHA, similar in function to the `.gitmodules` file when using git submodules.

`nupic.core` binary files are located at `https://s3-us-west-2.amazonaws.com/artifacts.numenta.org/numenta/nupic.core/nupic_core-<SHA>-<PLATFORM><BIT>.tar.gz`, where `SHA` is the `nupic.core` commit, `PLATFORM` is either "darwin" or "linux", and `BIT` is "64" (we do not publish 32b binaries at this time).

When NuPIC builds via `python setup.py`, the appropriate binary for `nupic.core` is fetched specified by the commit SHA specified by the `NUPIC_CORE_COMMITISH` configuration variable in `.nupic_modules`. `NUPIC_CORE_COMMITISH` can be any git revision that was published previously to S3 by the `nupic.core` build system. 

If the binary download fails for any reason, the failover process is to clone `nupic.core` locally using the `NUPIC_CORE_REMOTE` and `NUPIC_CORE_COMMITISH` configuration variables specified in `.nupic_modules`.  `NUPIC_CORE_REMOTE` can be any git repository url, including a local file path. For example, the default case will be a specific commit SHA, but `NUPIC_CORE_COMMITISH` can also be a branch ("master" vs "my-feature-branch"), or a reference, like `HEAD` or `FETCH_HEAD`.

User overrides
--------------

During the course of development, a user may want to experiment with different versions of nupic.core.  There are multiple ways to do this:

1. A user may override the defaults checked in at `.nupic_modules` by creating a file named `.nupic_config` in either the project root or user $HOME.  The format is identical to that of `.nupic_modules`, and as such you should copy it first, and then modify it to suit your needs:

        cp .nupic_modules .nupic_config

    The file will look something like this:

        # Default nupic.core dependencies (override in optional .nupic_modules)
        NUPIC_CORE_REMOTE = 'git://github.com/numenta/nupic.core.git'
        NUPIC_CORE_COMMITISH = '90df8f1ef9eabda03695a9aa60c8029fe3540b9e'

    Then, edit `NUPIC_CORE_REMOTE` and `NUPIC_CORE_COMMITISH` as necessary.

    **Note:** During build, CMake will look in two places before loading the default config file.  First, it will check the root of your NuPIC repository, and then $HOME.

2. As an alternative to #1, the user may build and install nupic.core independently and bypass the clone/build phase during the nupic build by specifying `NUPIC_CORE` cmake option.

        git clone https://github.com/numenta/nupic.core
        mkdir -p nupic.core/build/scripts
        cd nupic.core/build/scripts
        cmake ../../src -DCMAKE_INSTALL_PREFIX=../release
        make -j4
        make install

    At this point, the built installation will be at `../release` (relative to the `scripts` directory used during the build).  Should the user want to install to an alternative location, they can do so by specifying `-DCMAKE_INSTALL_PREFIX` CLI option to `cmake`.  For example: `cmake -DCMAKE_INSTALL_PREFIX=/opt/nupic.core ../../src`, in which case the nupic.core binaries will be in `/opt/nupic.core/bin`, the library at `/opt/nupic.core/lib/libnupic_core.*`, and headers in `/opt/nupic.core/include/nta`.  Then, to build and install nupic:
        
        cd $NUPIC
        python setup.py develop --cmake_options="-DNUPIC_CORE=<path to nupic.core described above>/build/release"

Submitting changes upstream
---------------------------

First, commit your changes to nupic.core and submit a GitHub Pull Request in the nupic.core GitHub project.  Once merged, modify `.nupic_modules` specifying the appropriate nupic.core commit sha and submit a GitHub Pull Request in the NuPIC project.  Optionally clear out any old `.nupic_modules` files.