Numenta provides a [Vagrant](http://vagrantup.com) virtual machine instance you can download and run locally on OS X, Windows, or Linux. It will provide an environment guaranteed to be set up to run NuPIC without any fiddling. You do not need to configure your own VM. A working VM is provided below.

There're also instructions [How-to run NuPIC on Amazon EC cloud](Running-NuPIC-on-Amazon-EC2)

## Instructions

> These instructions are **detailed**, but they are not very hard to accomplish. Don't be intimidated by the number of steps. :)

1. Download and install [Virtual Box](https://www.virtualbox.org/). 4.3.0 is known to work with Vagrant 1.3.5 on OS X 10.9 Mavericks as of 2013-10-23.
1. Download and install [Vagrant](http://vagrantup.com) one of the following ways (on your host OS):
    - download and install from the [Vagrant website](http://downloads.vagrantup.com/tags/v1.3.5)
    - if you run Vagrant in Windows, you can run vagrant via MINGW32 or Cygwin. Ignore the .bat file and run the regular vagrant script if you are using Windows
    - Do not `sudo gem install vagrant` on *nix or Mac OS X: the rubygems repositories have an old version of vagrant which can't deal with the `nupic` box file, so you'll do best to download the binary from the above link.
    
1. Make a directory to run Vagrant and cd into that directory
    - By default, this directory will be mounting in the VM as /vagrant and the .bashrc in the VM is set up to use /vagrant as the NuPIC repo location.  Both of these can be modified but the easiest setup is to `vagrant init` from the NuPIC repo.
1. `vagrant init` : This will create `Vagrantfile` in the directory.
1. Edit `Vagrantfile`:
  - change line 10: `config.vm.box = "base"` to `config.vm.box = "nupic"`
  - Uncomment the setting `config.vm.box_url` (line 14) and set it to the following value. This is the URL of the actual virtual machine we have hosted on Amazon S3:
     - `config.vm.box_url = "https://s3-us-west-2.amazonaws.com/public.numenta.org/vagrant/nupic-current.box"`
1. Edit any other VM settings in `Vagrantfile` (you might want to change the CPUs and RAM allocation, or port forwarding).
2. `vagrant up`
  - downloads the VM from Amazon S3 (it's 635MB, so sit tight)
  - brings up the VM locally
  - __*may take a long time*__, depending on your internet connection
1. The default settings in `Vagrantfile` will make any files inside the current directory accessible from within the vm in the `/vagrant` directory
1. Expose NuPIC codebase to the vagrant instance
  - If you have the codebase checkout out, you can copy or move it into the current directory (soft links won't work)
  - If you don't, are on Unix, and have Github with command line integration installed on your machine, simply run: `git clone https://github.com/numenta/nupic.git`.
  - If you are on Windows, and have Github CLI, run this command prior to the clone command: `git config core.autocrlf false`. This prevents files from being converted to DOS format. To apply globally to all future Git clones, add the 'global' parameter: `git config --global core.autocrlf false`. Then, run `git clone https://github.com/numenta/nupic.git`.
1. Connect to the VM: `vagrant ssh`. On Windows, follow [the instructions here](http://docs-v1.vagrantup.com/v1/docs/getting-started/ssh.html) for using Putty and PuttyGen.

After connecting, you will be in the `/home/vagrant` directory on the virtual machine. Change directories to `/vagrant` directory, which should contain the NuPIC codebase. Follow the directions in the [README.md](https://github.com/numenta/nupic/blob/master/README.md) from here, and everything should run swimmingly.

### Tips
- suspend your VM with `vagrant suspend`
- destroy your VM with `vagrant destroy`

Both of the following snippets require that you be using a version 2 Vagrantfile. You can tell that you have a V2 configuration file if the following line is at the top of your Vagrantfile.

    Vagrant.configure("2") do |config|

#### More Memory

    config.vm.provider :virtualbox do |vb|
      # Use VBoxManage to customize the VM. For example to change memory:
      vb.customize ["modifyvm", :id, "--memory", "4096"]
      vb.customize ["modifyvm", :id, "--cpus", "4"]
    end

#### Dynamically assign Memory and CPUs to the VM.
To be able to dynamically set CPU and RAM by setting environment variables, add this snippet to your Vagrantfile:

    config.vm.provider :virtualbox do |vb|
      # Don't boot with headless mode
      # vb.gui = true

      if ENV.has_key?('VAGRANT_RAM')
        vb.customize ["modifyvm", :id, "--memory", ENV['VAGRANT_RAM']]
      end
      # Set CPUS
      if ENV.has_key?('VAGRANT_CPUS')
        vb.customize ["modifyvm", :id, "--cpus", ENV['VAGRANT_CPUS']]
      end
    end

Please note that this does no sanity checking, it hands your settings off to VirtualBox and lets it deal with them.