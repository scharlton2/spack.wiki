    # setup sudoers
    $ cd /etc
    $ su -
    # visudo # copy root to your login name
    
    # install vmware tools
    $ cd /tmp
    $ tar xvzf /media/VMware\ Tools/VMwareTools-10.1.5-5055693.tar.gz 
    $ cd vmware-tools-distrib/   
    $ sudo ./vmware-install.pl   # accept all defaults   
    
    # fix CA(certs) for USGS LAN
    $ sudo scp charlton@igskahcmgslih04:/etc/pki/ca-trust/source/anchors/* .
    $ sudo update-ca-trust
    $ sudo update-ca-trust extract
    $ sudo update-ca-trust enable
    
    # setup for spack
    $ sudo yum install environment-modules
    $ sudo yum install gcc gcc-c++ gcc-gfortran git
    
    # install spack
    $ git clone https://github.com/llnl/spack.git
    $ . spack/share/spack/setup-env.sh
    
    # build gcc 5.3.0
    $ spack install gcc @5.3.0
    
    # prepare for qt build w/ webkit
    $ sudo yum install mesa-libGL-devel fontconfig-devel libicu-devel libXcomposite-devel libxml2-devel
    $ sudo yum install libXrender-devel libxslt-devel flex bison gperf ruby
    $ sudo yum install xcb-util-image-devel xcb-util-keysyms-devel xcb-util-wm-devel
    
    # install editor
    $ sudo yum install emacs