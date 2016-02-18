```bash
# Install some basics
sudo apt-get update -y
sudo apt-get install git -y
# Clone nupic.core and nupic
git clone https://github.com/numenta/nupic.core.git
git clone https://github.com/numenta/nupic.git

# Set some environment vars for our checkouts that we'll need later
# (you'll probably want this in your .bashrc or .bash_profile)
export NUPIC=$HOME/nupic
export NUPIC_CORE=$HOME/nupic.core

# Get the latest pip, not through apt-get!
curl https://bootstrap.pypa.io/get-pip.py | sudo python


```