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

# Prereqs (webkit)

sudo yum install fontconfig-devel
   depends freetype-devel zlib-devel

sudo yum install libicu-devel

install by hand? https://github.com/google/leveldb

sudo yum install libXcomposite-devel

sudo yum install libXrender-devel

sudo yum install libxslt-devel
    depends libgcrypt-devel libgpg-error-devel

su - -c "yum install flex bison gperf ruby"

Install qt 5.5.1

    $ spack install qt @5.5.1 +opengl +webkit |& tee qt@5.5.1.log


sudo can be replaced by 'su - -c "command args"'

mkdir ~/.spack/manual_mirror
emacs ~/.spack/mirrors.yaml
mv mesa-17.1.5.tar.xz ~/.spack/manual_mirror/mesa/.
[charlton@carbon ~]$ cat ~/.spack/mirrors.yaml
mirrors:
  manual: file:///home/charlton/.spack/manual_mirror
  >> 281   xcb.cpp:38:27: error: xcb/xcb_icccm.h: No such file or directory
  >> 282   xcb.cpp:42:27: error: xcb/xcb_image.h: No such file or directory
  >> 283   xcb.cpp:43:29: error: xcb/xcb_keysyms.h: No such file or directory
 
helpful commands:
$ repoquery -q -l --plugins libicu-devel # list files installed by yum install libicu-devel
