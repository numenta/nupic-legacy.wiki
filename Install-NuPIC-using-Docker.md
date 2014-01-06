One of the biggest challenges of getting NuPIC up and running is managing dependencies. By using [Docker](http://www.docker.io), we hope to streamline this as much as possible, and eliminate dependency hell. Docker is a virtualization method which leverages Linux containers (LXC) to create lightweight and portable environments for running code with all of the required dependencies. Therefore, Docker will only run on Linux. However, other operating systems can create virtual machines to host Linux, which in turn will host the Docker container. We will show the steps for setting up NuPIC on Ubuntu and OSX below. Docker is supported on the following Linux distributions: Ubuntu, Arch, Gentoo, and Fedora.

Allan Costa, a member of the NuPIC community built a Dockerfile which we are currently using: https://github.com/allanino/docker-nupic

## Installing on Ubuntu (Precise 12.04 and Raring 13.04)
### Install Docker
Install Docker by following the instructions found here: http://docs.docker.io/en/latest/installation/ubuntulinux/

### Install NuPIC from Allan's Docker repository:
Pull Allan's Docker:
```
sudo docker pull allanino/nupic
```

Get the Dockerfile recipe from Github:
```
wget "https://raw.github.com/allanino/docker-nupic/master/Dockerfile" Dockerfile
```

Build the image from the Dockerfile:
```
sudo docker build -t="allanino/nupic" .
```
### Test it out
Run the Python unit tests:

    sudo docker run allanino/nupic /bin/bash -c "cd /usr/bin/nta/eng/;./bin/run_tests.sh"

Run the C++ tests:
```
sudo docker run allanino/nupic /bin/bash -c "/usr/bin/nta/eng/bin/htmtest"
sudo docker run allanino/nupic /bin/bash -c "/usr/bin/nta/eng/bin/testeverything"
```

Run the hotgym example:
```
sudo docker run allanino/nupic /bin/bash -c "python /usr/local/src/nupic/examples/opf/clients/hotgym/hotgym.py"
```
```
sudo docker run allanino/nupic /bin/bash -c "python /usr/local/src/nupic/examples/opf/bin/OpfRunExperiment.py /usr/local/src/nupic/examples/opf/experiments/multistep/hotgym/"
```