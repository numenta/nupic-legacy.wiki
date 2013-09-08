> Source: [Got NuPIC Running in EC2]
(http://lists.numenta.org/pipermail/nupic_lists.numenta.org/2013-July/000691.html)

1. Start an Amazon EC2 instance
  - Use Quick Launch Instance
  - Amazon Linux AMI 2003.03.01
  - Use Medium (micro instance fails to compile, probably a memory error)
2. Remote connect to EC2 instance using SSH and install dependencies:

        sudo yum -y install python-pip
        sudo yum -y groupinstall 'Development Tools'
        sudo yum -y install python-devel
        sudo yum -y install openssl-devel
        cd ~
        sudo yum -y install git
        git clone https://github.com/numenta/nupic

3. Replace pip with python-pip in $NUPIC/build.sh (Even if I create an alias correctly and is available from my prompt, the alias is not recognized while building NuPIC. I believe the right approach would be to verify in build.sh that the alias is set, and if not, set it to python-pip; l'll be happy to help with a small pull request here).
4. Follow the instructions from the WIKI. Make sure all the environment variables are set.

***

> Source: [Successful build on Amazon EC2 free instance](http://lists.numenta.org/pipermail/nupic_lists.numenta.org/2013-June/000317.html)

I was able to successfully build and run the tests.

All the problems I encountered were related to the setup of the OS image.
I had to install following packages:
yum groupinstall "Development Tools"
yum install python-devel
yum install openssl-devel

I also ran into g++ internal error. After searching on the web, it turned out  that there wasn't enough memory for the compiler to complete its job.

I followed instructions suggested on this thread: <https://forum.litecoin.net/index.php?topic=2416.0> to define swap file and that solved the problem.