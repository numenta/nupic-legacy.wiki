just a quick draft. 

Some if the static bundeled libraries will now be moved to **shared libs** (so they don't bloat the NUPIC codebase, are up-to-date, etc). 

One of these are Python modules, extra libraries for python. In NUPIC these are used now: 
_numpy, Crypto,  PIL,  matplotlib,  pkg_resources.py,  psutil,  pylab.py,  pytz,  simplejson,  tweepy,  yaml_. 

To install them on your system: 

 * install from your systems repository (eg. search for python-numpy, python2-numpy, ...) 
 * use [pip](https://pypi.python.org/pypi/pip)
   * install system-wide (needs root) : `sudo pip install numpy`
   * use [`virtualenv` for python](http://stackoverflow.com/questions/1534210/use-different-python-version-with-virtualenv) and then use `pip`. 

 