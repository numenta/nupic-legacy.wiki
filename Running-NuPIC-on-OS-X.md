# Mac OS X 10.9 Mavericks

Updated: 23 Jan 2014

### Fresh Install
For a simple build with the code straight from GitHub, you will need the following:

1. OS:
    1. [OS X 10.9 Mavericks](https://itunes.apple.com/us/app/os-x-mavericks/id675248567) - for older Macs, this is a free upgrade and generally fairly painless
1. Dev Tools:
    1. [XCode](https://itunes.apple.com/us/app/xcode/id497799835) - version 5 or later
    1. Command Line Tools (OS X Mavericks) for XCode
        1. **XCode** > **Open Developer Tool** > **More Developer Tools** or `xcode-select --install`
1. Package Managers
    1. [homebrew](http://brew.sh/)
    1. Make sure your brew is healthy and up to date with
      * `brew update`
      * `brew doctor` (and fix any issues)
1. Shell environment variable configuration in your ~/.profile file (or other file loaded by your shell):

        # Target source/repo path (where you cloned the repo). Defaults to $PWD
        export NUPIC=~/dev/nupic
        # NTA installation path
        export NTA=$NUPIC/nta/eng
        # Convenience variable for temporary build files
        export BUILDDIR=/tmp/ntabuild
        # Number of jobs to run in parallel (optional)
        export MK_JOBS=3
        # Set up the rest of the necessary env variables. Must be done after
        # setting $NTA.
        source $NUPIC/env.sh

    [More info](https://github.com/numenta/nupic/blob/master/README.md#installation)

1. Install and configure packages (python package includes pip)
    1. `brew install automake libtool freetype python `
    1. `ln -s /usr/local/include/freetype2 /usr/local/include/freetype`
1. Install Python libraries using pip
    1. `sudo pip install -r $NUPIC/external/common/requirements.txt` (NOTE: be sure to do with sudo, and if using pip 1.5 or later, specify `--allow-all-external --allow-unverified PIL --allow-unverified psutil` in the CLI arguments to pip)

        If using pip 1.5 or later:

            sudo pip install --allow-all-external --allow-unverified PIL --allow-unverified psutil -r $NUPIC/external/common/requirements.txt

### Build
1. `$NUPIC/build.sh`
1. [Test it out!](https://github.com/numenta/nupic/tree/master#try-it-out)

### Versions
    $ python -V
    Python 2.7.5 or 2.7.6

    $ pip -V
    pip 1.4.1 from /Library/Python/2.7/site-packages (python 2.7)

    $ clang -v
    Apple LLVM version 5.0 (clang-500.2.79) (based on LLVM 3.3svn)
    Target: x86_64-apple-darwin13.0.0
    Thread model: posix


# Mac OS X 10.8 Mountain Lion and older

The C++ build relies on compiler flags which were added in XCode 5. XCode 5 requires OS X 10.9 Mavericks. Updating to Mavericks and XCode 5 is by far the easiest way to build NuPIC.

If you do want to try with pre-Mavericks XCode, these links may help:
  * https://github.com/numenta/nupic-darwin64
  * [Previous version of this page](https://github.com/numenta/nupic/wiki/Running-NuPIC-on-OS-X/d7e4c9bd7fb8afc4b18a6b819f974000cd8e14b4)
  * Search the [mailing list archives](http://numenta.org/lists/) for more info

* Notes:
    * Python versions:
        * Previous combinations of OS X and NuPIC required Python 2.6, and did not work with Python 2.7.
    * Compiler:
        * Apple changed core compiler features with OS X 10.9, so some compiler / make file modification are required for older versions.

# XCode project support

* There's an effort to enable building as an XCode project.
* TODO: Convert email thread below into this wiki page
    * http://lists.numenta.org/pipermail/nupic_lists.numenta.org/2013-August/000789.html