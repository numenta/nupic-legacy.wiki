1. Start an Amazon EC2 instance
  - Use Quick Launch Instance
  - Amazon Linux AMI 2003.03.01
  - Select Medium Instance (Micro instance fails to compile due to insufficient memory)
2. Remote connect to EC2 instance using SSH and install dependencies:

        sudo yum -y install python-pip
        sudo yum -y groupinstall 'Development Tools'
        sudo yum -y install python-devel
        sudo yum -y install openssl-devel
        cd ~
        sudo yum -y install git
        git clone https://github.com/numenta/nupic

3. Replace pip with python-pip in $NUPIC/build.sh
4. Follow the instructions from the WIKI