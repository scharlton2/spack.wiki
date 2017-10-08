    xcode-select --install
    git clone https://github.com/llnl/spack.git


    # test installation by installing libelf
    . spack/share/spack/setup.sh     # assuming bash shell
    spack install libelf
    ...
    ==> Successfully installed libelf
      Fetch: 0.00s.  Build: 5.09s.  Total: 5.09s.
    [+] /Users/charlton/spack/opt/spack/darwin-sierra-x86_64/clang-8.1.0-apple/libelf-0.8.13-fmsm33jpyzvyfqcobdyhpms2mkcqgdfe
