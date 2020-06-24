Building on Ubuntu 18.04 is rather straight-forward:

1. Make sure that you have the following packages available:
  `apt install git autoconf build-essential`
2. clone the git repository:
  `git clone https://github.com/SCROOM-plugin-cpp/SCROOM-plugin-cpp.git`
3. `cd` into the SCROOM-plugin-cpp folder
4. initialize the submodule: `git submodule init && git submodule update`
4. do `autoreconf -i` followed by `./configure`
5. build SCROOM through `make -j4`