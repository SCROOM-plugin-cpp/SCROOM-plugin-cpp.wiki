Copied manually from:
https://gitlab.com/sep-group-2/scroom/-/wikis/Setting-up-a-Windows-Development-Environment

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
