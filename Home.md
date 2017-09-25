Install Scientific Linux 6.7 from SL-6.7-x86_64-DVD.iso
update all packages:

    $ su -
    # yum update

Add your user account to the sudoers list:

    $ su -
    # visudo  # copy settings from root using vi commands
    # exit

Install environment-modules

    $ sudo yum install environment-modules

Install spack requirements

    $ sudo yum install gcc gcc-c++ gcc-gfortran git

Install spack

    $ git clone https://github.com/llnl/spack.git

Load spack environment

    $ . spack/share/spack/setup-env.sh  # for bash shell

