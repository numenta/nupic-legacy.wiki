## OS X 10.9 Mavericks (17 Dec 2013)

1. Fresh Install: 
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
        1. `brew install automake`
1. Follow NuPIC [README](https://github.com/numenta/nupic/blob/master/README.md) build instructions, with one exception:
    1. Make sure to use **sudo** when installing pip requirements:
        1. `sudo pip install -r external/common/requirements.txt`
1. Verify Versions (Optional)
    1. `python -V`
    1. `pip -V`

**Brev to expand details on specific working versions of python, c, etc, etc, here soon.**

## OS X 10.8 Mountain Lion and older

* If having troubles, try: https://github.com/numenta/nupic-darwin64
* Previous combinations of OS X and NuPIC required Python 2.6, and did not work with Python 2.7.
* Apple switched to LLVM with OS X 10.9, so some compilier modification may be expected on older versions.
* For specific help with older versions, please consult the history of this wiki page, and try the mailing list archives.


## XCode project support

* There's an effort to enable building as an XCode project.
* TODO: Convert email thread below into this wiki page
* http://lists.numenta.org/pipermail/nupic_lists.numenta.org/2013-August/000789.html
