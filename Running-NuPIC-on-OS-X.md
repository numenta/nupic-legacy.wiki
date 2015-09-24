# Yosemite

[![Compiling NuPIC on OS X Yostemite](http://img.youtube.com/vi/sxb_Zrls7Zs/hqdefault.jpg)](http://www.youtube.com/watch?v=sxb_Zrls7Zs)

# Mac OS X 10.9 Mavericks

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
1. Install and configure packages

        brew install automake libtool cmake

1. Install pip

        sudo easy_install pip

1. [Follow the README instructions](https://github.com/numenta/nupic)


# Mac OS X 10.8 Mountain Lion and older

The C++ build relies on compiler flags which were added in XCode 5. XCode 5 requires OS X 10.9 Mavericks. Updating to Mavericks and XCode 5 is by far the easiest way to build NuPIC.

If you do want to try with pre-Mavericks XCode, these links may help:
  * https://github.com/numenta/nupic-darwin64
  * [Previous version of this page](Running-NuPIC-on-OS-X/d7e4c9bd7fb8afc4b18a6b819f974000cd8e14b4)
  * Search the [mailing list archives](http://numenta.org/lists/) for more info

* Notes:
    * Python versions:
        * Previous combinations of OS X and NuPIC required Python 2.6, and did not work with Python 2.7.
    * Compiler:
        * Apple changed core compiler features with OS X 10.9, so some compiler / make file modification are required for older versions.

For working around the -mno-fused-madd error when using pip to install dependencies, prepending the following will downgrade the error to a warning:

        ARCHFLAGS=-Wno-error=unused-command-line-argument-hard-error-in-future


# XCode project support

* There's an effort to enable building as an XCode project.
* TODO: Convert email thread below into this wiki page
    * http://lists.numenta.org/pipermail/nupic_lists.numenta.org/2013-August/000789.html