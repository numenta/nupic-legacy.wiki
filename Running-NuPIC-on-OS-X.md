### OS X 10.9 Mavericks (17 Dec 2013)

1. Fresh Install: 
    1. OS:
        1. [OS X 10.9 Mavericks](https://itunes.apple.com/us/app/os-x-mavericks/id675248567)
        1. OS Updates
    1. Dev Tools:
        1. [XCode](https://itunes.apple.com/us/app/xcode/id497799835)
        1. XCode Updates
        1. Command Line Tools (`xcode-select --install`)
    1. Package Managers
        1. [homebrew](http://brew.sh/)
        1. [pip](http://www.pip-installer.org/en/latest/installing.html)
    1. Packages
        1. `brew upgrade`
        1. `brew install automake`
1. Follow [README](https://github.com/numenta/nupic/blob/master/README.md) instructions, with one exception:
    1. Make sure to use **sudo** when installing pip requirements:
        1. `sudo pip install -r external/common/requirements.txt`


### XCode project support

There's an effort to enable building as an XCode project.
TODO: Convert email thread below into this wiki page

http://lists.numenta.org/pipermail/nupic_lists.numenta.org/2013-August/000789.html
