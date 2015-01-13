- [missing `Python.h` file](#missing-pythonh-file)
- [`python setup.py develop` fails because of missing capnp include](#python-setuppy-develop-fails-because-of-missing-capnp-include)

### missing `Python.h` file

You must install Python 2.7 development headers. This will be different depending on your environment. 

- [OS X](http://docs.python-guide.org/en/latest/starting/install/osx/)
- Ubuntu: `sudo apt-get python-dev`
- Debian: `sudo yum install python-dev`

### `python setup.py develop` fails because of missing capnp include

See <https://github.com/numenta/nupic/issues/1719>.