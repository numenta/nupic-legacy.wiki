# Installation

> **NOTE**: The instructions below do **not** work with 32b systems. 

## OS X (10.9 & 10.10)

    pip install nupic

## Linux

    pip install https://s3-us-west-2.amazonaws.com/artifacts.numenta.org/numenta/nupic/releases/nupic-0.0.38-cp27-none-linux_x86_64.whl

> The Linux wheel file is hosted on AWS S3 instead of on the standard PyPi servers because of [Linux wheels are not allowed to be uploaded to pypi](https://bitbucket.org/pypa/pypi-metadata-formats/issue/15/enhance-the-platform-tag-definition-for) yet. 

## Important Notes!
- If you already have NuPIC installed (via pip or `python setup.py install` from the source code), you will need to either uninstall it (`pip uninstall nupic`) or use the `--ignore-installed` flag.
- You may need to use the `--user` flag for the commands above to install in a non-system location (depends on your environment).
- You may need to `pip install wheel` and add the `--use-wheel` option if you have an older pip version (wheels are now the default binary package format for pip)

# Test it

[Download this zip file](https://dl.dropboxusercontent.com/u/22292/nupic-test.zip), unpack it somewhere, and follow the directions in the README.