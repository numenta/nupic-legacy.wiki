#### Install some basics

```bash
sudo apt-get update -y
sudo apt-get install git -y
```

#### Clone nupic.core and nupic
```bash
git clone https://github.com/numenta/nupic.core.git
git clone https://github.com/numenta/nupic.git
```

#### Set some environment vars

These point to our checkout directories. We'll need them later for running tests and scripts. (You'll probably want this in your `.bashrc` or `.bash_profile`.)
```bash
export NUPIC=$HOME/nupic
export NUPIC_CORE=$HOME/nupic.core
```

#### Get the latest pip

Notice we are not using `apt-get` because it provides a very old version of pip that is hard to update properly. 

```bash
curl https://bootstrap.pypa.io/get-pip.py | sudo python
```

#### Downgrade to GCC 4.8

Ubuntu 15 comes with GCC 5.2, which doesn't yet work with NuPIC.

```bash
sudo apt-get install gcc-4.8 g++-4.8 -y
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 10
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 20
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-5 10
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 20
```