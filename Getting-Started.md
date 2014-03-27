<table>
<tr>
  <td>
    <img src="https://github.com/numenta/nupic/wiki/images/icons/warning.png"/>
  </td>
  <td>
    This page has been replaced with the <a href="Home">HOME</a> page. <strong>CONTENT WILL BE REMOVED SOON!</strong>
  </td>
</tr>
</table>

* * *
* * *
* * *
* * *
* * *
* * *
* * *
* * *
* * *


If you haven't already, please peruse <http://numenta.org> for details about NuPIC, the CLA, and the Numenta Mission.

> For a high-level introduction to what NuPIC is and why it exists, see [this YouTube video](http://www.youtube.com/watch?v=5r1vZ1ymrQE) of our presentation at OSCON from July, 2013.

## Getting the code (read-only)

* Follow the [Github instructions](https://help.github.com/articles/set-up-git) to set up git.
* Clone the repository: `git clone https://github.com/numenta/nupic.git`

## Getting the code (for developers)

* Create a [Github account](https://github.com/) if you don't have one already.
* Install [git](http://git-scm.com/).
* [Generate a key pair](https://help.github.com/articles/generating-ssh-keys) for Github
* Follow the [Github instructions](https://help.github.com/articles/fork-a-repo) to fork and clone the repository and set up an upstream remote.

## NuPIC Installation

See the [installation instructions](https://github.com/numenta/nupic/blob/master/README.md#installation).

Available howtos for Running NuPIC on: 
* [Linux, OSX, and Windows, using Docker](Install-NuPIC-using-Docker)
* [Linux](Install-Nupic-on-ubuntu-13.04)
* [Mac OSX](Running-NuPIC-on-OS-X)
* [Raspberry Pi](Running-NuPIC-on-Raspberry-Pi)
* [a virtual machine](Running-NuPIC-in-a-Virtual-Machine)
* [Amazon EC2](Running-NuPIC-on-Amazon-EC2)
* [Crouton (Ubuntu), Chromebook] (Running-NuPIC-on-Crouton-Ubuntu-Chromebook)

## Installation FAQ

### Build failure - cannot find glibtoolize

Make sure libtoolize is installed. On OS X, install [homebrew](http://brew.sh/) if you don't have it, then run `brew install libtool`.

## Next Steps

* Read about the [Online Prediction Framework](Online-Prediction-Framework)
* Look through the simple model code in $NUPIC/examples/opf/clients/hotgym/hotgym.py
* Check out other uses:
    * [Linguist](https://github.com/chetan51/linguist) - Learns text and predicts upcoming letters.
    * [Spatial classification](Spatial-Classification) is a classification/clustering task where we classify (=assign labels) to data (one or more input fields) 
    * [Temporal classification](Temporal-Classification) here time plays a role. We try to say "the sequence A-B-C-D looks like LabelABCDSequence"
    * [Prediction](Online-Prediction-Framework) to predict next (nth step) value in future. 
    * [Anomaly detection](Anomalies) to say how weird/unexpected your input sample is. 
    * just create a [SDR](Sparse-Distributed-Representations) of the data.