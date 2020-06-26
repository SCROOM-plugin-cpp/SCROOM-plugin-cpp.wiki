The intention of the Windows build is to use tools that allow native compilation similar to the build on Linux, as much as possible. 
To that end, MSYS2 is used to emulate a Linux build environment.

You first need to build the Scroom core app, and then build the Scroom plugins that reside in this repository.

# Setting up a Windows VM
Using a dedicated VM is of course not necessary but very convenient for separating everything from your native environment, reverting to snapshots etc.
The pre-built VMs from Microsoft are quite handy for this purpose. If you have the resources, do yourself a favor and give the VM 4GB of RAM and 4 CPU cores.

# Setting up MSYS
In order to keep the building somewhat simple, we will be using the MSYS platform. To set it up, follow these steps.

Download the MSYS x64 One-Click Installer from https://www.msys2.org/ and execute it
Install MSYS with the default parameters, do not change the install path!

Open an MinGW shell by executing C:\msys64\mingw64.exe

Install the required packages by invoking the following commands

```
# First update the cache. If you're asked to close the terminal and run the upgrade again, do it
pacman -Syu
# Next, install all required packages. This list may be updated in the future
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-boost mingw-w64-x86_64-gtk2 mingw-w64-x86_64-glade mingw-w64-x86_64-libglade mingw-w64-x86_64-gtest libtool pkg-config mingw-w64-x86_64-dlfcn automake autoconf doxygen make ccache git
```

# Building on Windows
1. Switch to the branch that you want to build
2. Create a folder somewhere into which you want Scroom to be built, e.g. `C:/Users/User/Desktop/scroombuild`
3. Open a MinGW prompt (`C:\msys64\mingw64.exe`)
4. Change to the directory where the Scroom repository is located
5. Invoke `autoreconf -i`
6. Invoke `./configure --prefix=C:/Users/User/Desktop/scroombuild`. If you are using a different folder, change the prefix accordingly. Important: Make sure to use forward slashes in the path
7. Invoke `make install-win-portable`

The folder C:/Users/User/Desktop/scroombuild should now contain the Scroom executable and all libraries it requires. Simply run scroom.exe and everything should work. The application is fully portable so you should be able to copy the folder to any other Windows machine and run Scroom there.

Note: Copied manually from: https://gitlab.com/sep-group-2/scroom/-/wikis/Setting-up-a-Windows-Development-Environment and https://gitlab.com/sep-group-2/scroom/-/wikis/Building-Scroom-on-Windows