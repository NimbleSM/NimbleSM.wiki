**The following instructions were tested with Ubuntu 20.04**

***

# Prerequisites
## Python
python3 should be the default python version (for exodus)
```shell
$ /usr/bin/env python --version
Python 3.8.2
```
You may need to install python3 and the python-is-python3 packages, as well as pip3.

```shell
sudo apt install python3 python-is-python3 python3-pip
```

Finally, install the following python libs (sudo pip3 install libname):
* numpy

## gnu compiler
Use gnu compiler 8.x as 9.x has not yet been tested with some libraries. Use update-alternative or manual symbolic link if necessary.
gcc, g++, gfortran


```shell
sudo apt install gcc-8 g++-8 
sudo update-alternative --install /usr/bin/gcc gcc /usr/bin/gcc-8 50 
sudo update-alternative --install /usr/bin/g++ g++ /usr/bin/g++-8 50
```

## Dev tools
git, cmake, boost, libx11-dev
Kokkos: Boost's version should be >=1.67 (default ubuntu package is >= 1.71)
Seacas: X11

```shell
sudo apt install git cmake libboost-all-dev libx11-dev
```

# Software
**The following install scripts can be found in [this archive](files/install.zip)**
The file set_environment.sh contains variables that will affect compilation options, such as building with MPI support, Trilinos, Kokkos, ArborX, location of libraries, etc...

## mpi

```shell
sudo apt install openmpi-bin
```

## Kokkos

```shell
Kokkos_install.sh
```

## ArborX
ArborX requires at least 6GB of memory (physical + swap) to build (June 2020, g++ 8.4)

```shell
ArborX_install.sh
```

## Exodus
Exodus is included in the SEACAS set of software. Among other software, Exodiff is an essential application within SEACAS that depends on Exodus, and that is used by NimbleSM to perform tests.
To build it, SEACAS' "TPL" (third-party libraries) shall be built first. Then, the cmake-config script shall be launched from a temporary build subfolder. This procedure is automatised by the Exodus_install.sh script

```shell
Exodus_install.sh
```

/!\ add "[SEACAS_DIR]/bin" to your path. For example, add this to your .profile (provided that SEACAS is installed in $HOME/nga/seacas) :
```bash
# set PATH so it includes SEACAS bin folder if it exists
if [ -d "$HOME/nga/seacas/bin" ] ; then
    PATH="$HOME/nga/seacas/bin:$PATH"
fi
```

## NimbleSM
NB: Seems better to compile with mpic++ (g++ wrapper) even if MPI is disabled.

```shell
NimbleSM_install.sh
```

## Paraview
http://www.paraview.org/download

No installation. Untar the file and run the executable files. Requires python3.
