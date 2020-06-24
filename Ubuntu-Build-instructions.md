Building on Ubuntu 18.04 is rather straight-forward (see also the `travis` script in the project's root:

1. Make sure that you have the following packages available:
```
apt install git autoconf build-essential libboost-test-dev libboost-dev libboost-filesystem-dev\
libboost-program-options-dev libboost-system-dev libboost-thread-dev libgtest-dev\
google-mock libcairo2-dev libglade2-dev libglib2.0-dev libgtk2.0-dev libtiff5-dev\
pkg-config doxygen graphviz ccache libc6-dev
```
2. clone the git repository:
  `git clone https://github.com/SCROOM-plugin-cpp/SCROOM-plugin-cpp.git`
3. `cd` into the SCROOM-plugin-cpp folder
4. initialize the submodule: `git submodule init && git submodule update`
5. follow the steps in the `travis` file, or do a `chmod 755 ./travis` and compile using that script: `./travis`