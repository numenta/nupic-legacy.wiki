# Mac OS X 10.9 Mavericks

Updated: 23 Dec 2013

### Fresh Install 
1. OS:
    1. [OS X 10.9 Mavericks](https://itunes.apple.com/us/app/os-x-mavericks/id675248567)
    1. OS Updates
1. Dev Tools:
    1. [XCode](https://itunes.apple.com/us/app/xcode/id497799835)
    1. XCode Updates
    1. Command Line Tools (OS X Mavericks) for XCode
        1. **XCode** > **Open Developer Tool** > **More Developer Tools**
1. Package Managers
    1. [homebrew](http://brew.sh/)
    1. [pip](http://www.pip-installer.org/en/latest/installing.html)
1. Packages
    1. `brew upgrade`
    1. `brew install automake libtool`

### Build
Follow basic [NuPIC build instructions](https://github.com/numenta/nupic/blob/master/README.md), with one exception:

* Make sure to use **sudo** when installing pip requirements:
    * `sudo pip install -r external/common/requirements.txt`

### Versions
    $ python -V
    Python 2.7.5

    $ pip -V
    pip 1.4.1 from /Library/Python/2.7/site-packages (python 2.7)

    $ clang -v
    Apple LLVM version 5.0 (clang-500.2.79) (based on LLVM 3.3svn)
    Target: x86_64-apple-darwin13.0.0
    Thread model: posix


# Mac OS X 10.8 Mountain Lion and older

* If having troubles, try: 
    * https://github.com/numenta/nupic-darwin64
    * [Previous version of this page](https://github.com/numenta/nupic/wiki/Running-NuPIC-on-OS-X/d7e4c9bd7fb8afc4b18a6b819f974000cd8e14b4)
    * Search the [mailing list archives](http://numenta.org/lists/) for more info
* Notes:
    * Python versions:
        * Previous combinations of OS X and NuPIC required Python 2.6, and did not work with Python 2.7.
    * Compiler:
        * Apple changed core compiler features with OS X 10.9, so some compilier modification may be expected on older versions.


# XCode project support

* There's an effort to enable building as an XCode project.
* TODO: Convert email thread below into this wiki page
    * http://lists.numenta.org/pipermail/nupic_lists.numenta.org/2013-August/000789.html