# If you don't want bothering with the installation: you can use "docker" or "nix"

For nix instructions, see [here](#nix-based-installation-for-macintosh-and-linux-systems).

docker provides you with a sort of virtual machine where everything needed ESTER is ready.

Under linux ubuntu:
You may install docker with the guidelines: https://docs.docker.com/engine/install/ubuntu/

Download the image with:

```shell
sudo docker pull esterproject/2021:03
```
Then:

```shell
sudo docker run -it --user=1000:1000 --env="DISPLAY" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" esterproject/2021:03
```
you are logged on the virtual machine where ESTER can run. Just try:

```shell
mkdir runs
cd runs
ester 1d -M 3 -o M3.h5 # generate a 1D 3 solar mass ZAMS model
ester 2d -i M3.h5 -Omega_bk 0.3 -o M3O3.h5 # generate a 2D model rotating at 30% of the equatorial Keplerian angular velocity
```
You are ready to play with ESTER.

Installation on a **Macintosh machine** may be painful. If you are in a hurry then the use of 'docker' is recommended. So you first install the docker app (docker desktop); then download the image (see above), and then
install or reinstall xquartz. Open xquartz goto preferences-> security check "Allow connections from network clients", then re-open a terminal

```shell
xhost +localhost
docker run -it -e DISPLAY=host.docker.internal:0 esterproject/2021:03
mkdir runs
cd runs
ester 1d -M 3 -o M3.h5 # generate a 1D 3 solar mass ZAMS model
ester 2d -i M3.h5 -Omega_bk 0.3 -o M3O3.h5 
```
Note that if you have problem with graphical display, try the -noplot option (ester 1d -noplot...). 


# Prerequisite for a complete installation
## Mandatory Libraries
ESTER uses ``BLAS``, ``CBLAS`` and ``LAPACK`` libraries. The performance of the code highly depends and the performances of these libraries. Therefore you should be careful to use an optimized and parallel implementation. You will also need ``python`` in order to run ester. ESTER now uses ``cmake`` as a build system, you will need it to compile the code.

The most common implementations are:
* The original [LAPACK](http://www.netlib.org/lapack/) implementation is on http://www.netlib.org/lapack/. It contains LAPACK and BLAS libraries, and [CBLAS](http://www.netlib.org/blas/#_cblas) can be downloaded separately.
* [ATLAS](http://math-atlas.sourceforge.net/) (Automatically Tuned Linear Algebra Software): An optimized (during installation) and parallel implementation of LAPACK, BLAS and CBLAS (be careful to use the ``--with-netlib-lapack-tarfile`` configure option to build the full implementation, otherwise some functions will be missing).
* Intel MKL: optimized and parallel version of LAPACK, BLAS and CBLAS.
* If you have root access to the machine where you want to install ESTER, you can install ``liblapack-dev`` and ``libblas-dev`` packages to install LAPACK, BLAS and CBLAS libraries.

* <code>HDF5</code>: used for standardized model input/output. It is also available [http://www.hdfgroup.org/downloads/ online], or in the <code>libhdf5-dev</code> package.

* <code>SWIG</code> is a software development tool that connects programs written in C and C++ with a variety of high-level programming languages. Using linux-ubuntu, SWIG is easily installed with ``sudo apt-get install swig''

* <code>Boost</code> a C++ library that can be obtained with sudo apt-get install libboost-all-dev

# Installing
In order to install ester on your machine:

## Download the code from the github repository
Clone the repository with:
```shell
$ git clone https://github.com/ester-project/ester.git
```
or 
```shell
$ git clone git@github.com:ester-project/ester.git
```
This will create a directory named ester that contains the source code of ESTER. Go to this directory, and create a build directory:

```shell
$ cd ester
mkdir build
```

## Configure and check all dependencies are installed
Ensure you are in the ``build`` directory and run:
```shell
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/local
```
### cmake options
You pass several options to ``cmake`` in order to configure your build:
 - ``-DCMAKE_CXX_COMPILER=icpc`` will tell cmake to use ``icpc`` as compiler for C++
 - ``-DCMAKE_Fortran_COMPILER=ifort`` will configure cmake to use Intel compiler for Fortran
 - ``-DCMAKE_INSTALL_PREFIX=$HOME/local`` will tell cmake to install ester into ``$HOME/local`` (by default, cmake will try to install to ``/usr/local``


Here are two examples to configure ESTER to be installed in home directory using Intel compilers:
```shell
ester/build$ cmake .. -DCMAKE_INSTALL_PREFIX=$HOME -DCMAKE_CXX_COMPILER=icpc -DCMAKE_Fortran_COMPILER=ifort
ester/build$ CC=/usr/bin/gcc-14 CXX=/usr/bin/g++-14 FC=gfortran-14 cmake .. -Wno-dev -DCMAKE_INSTALL_PREFIX=$HOME/ester/local -DPYTHON_NUMPY_INCLUDE_DIR=$HOME/miniforge3/envs/py312/lib/python3.12/site-packages/numpy/_core/include/
```

## Installing
Once ESTER is correctly installed, you can run ``make`` and ``make install`` in order to install it on your system:
```shell
ester/build$ make -j
ester/build$ make install
```
You also need to tune your paths to have access to the appropriate python library. Note that in the latest Ubuntu version (20.04), python2.7 is deprecated, and only python3 (actually 3.8) runs completely. So, for instance, you may implement in your .cshrc (or any equivalent):

```shell
setenv ESTER $HOME/ester
setenv PYTHONPATH $HOME/local/lib/python3/dist-packages/:$HOME/local/lib/python3/dist-packages/ester/
setenv LD_LIBRARY_PATH $HOME/local/lib/
```
Note that **specifying the environment variable ESTER is now crucial**. It allows the code to know where the files of Solar_compositions are.

## Additional data
If you want to use monochromatic opacity tables, namely using the <code>-opa mono</code> option, you need to download the opacity data file:

```shell
wget https://zenodo.org/records/6858178/files/OP_mono_master_grid_MESA_emesh.txt.xz
xz -d OP_mono_master_grid_MESA_emesh.txt.xz
mv mono_master_grid_MESA_emesh.txt $HOME/ester/tables/op_mono
cd $HOME/ester/tables/op_mono
your_fortran_compiler convert_txt_to_binary_hybrid.F90 -o convert_mono
convert_mono
```
Note that the size of file <code>OP_mono_master_grid_MESA_emesh.txt</code> is 7.4Gb. To be useful this is processed to a binary file with the fortran script <code>convert_txt_to_binary_hybrid.F90</code>, which generates <code>OP_mono_master_grid_MESA_emesh.bin</code> . The use of this latter is much quicker than the original text file, which can now be removed.

# Updating the code
If you installed ESTER from the github repository, getting the latest version of
the code is as simple as running:
```shell
ester$ git pull
```
from any subdirectory of <code>ester</code>. And you can compile the new version directly
with <code>make install</code> from the directory where you configured your installation. 
For instance from the <code>BUILD directory</code>:
```shell
ester$ cd build
ester/build $ make install
```
# Checking the Installation
To check the functionality of the program we are going to calculate the
structure of a star using the default parameter's values.

First create a directory where you want to save your models:
```shell
$ mkdir /tmp/ester-models
$ cd /tmp/ester-models
```

We can calculate the structure of a 1D non-rotating star:
```shell
/tmp/ester-models$ ester 1d
```

This will create a file called <code>star.out</code> that contains the model for this star:

```shell
/tmp/ester-models$ ls 
star.out
```
We can use this model as the starting point for the calculation of  2D rotating
star:
```shell
/tmp/ester-models$ ester 2d -i star.out -Omega_bk 0.5
```
The <code>-i</code> option specify the input model, while <code>-Omega_bk</code> provides the
rotation velocity as a fraction of the break-up velocity $\Omega_k = \sqrt{\frac{GM}{R_e^3}}$.

# Tutorial for an installation

## Prepare your computer with the required libraries

### Plain Linux distribution with GNU compilers

We give here as an example, the way we installed ESTER on a plain PC equipped with Ubuntu 14.04; it has also been tested with Ubuntu 16.04.

* First check that your computer has the gfortran, gcc, g++ compilers.
* under Ubuntu 14.04, you will easily install liblapack-dev and liblapack3 with the package manager. This also automatically install libblas-dev and libblas3 .
* We also recommend installing the pgplot5 package as it just needs an additional click! However, you need to check that libX11 is installed. Under Ubuntu 14.04, the package libx11-dev is needed.
* Next is the installation of cblas: this is not pre-compiled software of the distribution so you need to download it from the web, namely [http://www.netlib.org/blas/blast-forum/cblas.tgz cblas.tgz]. After unpacking the tarball and making the library, you should copy the file cblas.h to /usr/local/include and the file cblas_LINUX.a to /usr/local/lib/libcblas.a .
* If you wish to install HDF5 (recommended), look for the package '<code>libhdf5-dev</code>' and install it. There are some other HDF5-related packages that may be downloaded, none are appropriate for ESTER installation.
* When all the foregoing softs are ready
```shell
$ cd your_ester_directory
ester$ mkdir local
ester$ mkdir BUILD
ester$ cd BUILD
ester/BUILD$ cmake .. -DCMAKE_INSTALL_PREFIX=/absolute_path/ester/local
ester/BUILD$ make
ester/BUILD$ make install
ester/BUILD$ cd ../local/bin
ester/BUILD$ ester-check-models
```
that's it!

### On a Linux distribution with intel compilers
* If you have intel compilers, ifort and icpc, then things should be simpler. Usually, mkl contains the full lapack, blas, cblas bundle. Just install pgplot5.

### Nix-based installation for Macintosh and Linux systems

Installation on Macintosh has raised many difficulties. Very recently (January 2025), we found an elegant solution based on the packaging software <code>nix</code>, which works for OS versions later than 11. The instructions below also work for any Linux distribution.

First, install Nix following the instructions at https://nixos.org/download/. Alternatively, you can use the following one-liner for installing [Determinate Nix](https://github.com/DeterminateSystems/nix-installer)

```shell
curl -fsSL https://install.determinate.systems/nix | sh -s -- install --determinate
```

Once <code>nix</code> is installed and configured, clone the [ester repository](https://github.com/ester-project/ester), cd to it and run the command

```shell
nix-build  --out-link build
```

This will create a `build` directory with the ester executables. You can test the installation with

```shell
./build/bin/star1d -M 5 -noplot
```
- Note 1: Don't forget to point the `ESTER` environment variable to where you cloned ester before running the above command.
- Note 2: Optionally, you can run `export PATH=$ESTER/build/bin/:$PATH` to call `star1d` and the other ester commands directly (without the need of ./build/bin).
- Note 3: If you modify any of the source files, you can recompile by calling the `nix-build` command again.


For the sake of history and if it may help, here are the recommendations we used to give:

You can install Ester on Mac by following the same instructions as on a Linux machine. However you should set carefully the linker flags since Mac tends to install libraries in different location than Linux. As an example, here are the steps followed for the installation on a "naked" MacBook Pro.
*First check that the compilers gfortran, gcc, g++ (for instance) are installed
*Then you need the linear algebra libraries: [http://www.netlib.org/blas/#_cblas cblas.tgz], [http://www.netlib.org/lapack/lapack-3.5.0.tgz lapack-3.5.0.tgz], [http://www.netlib.org/blas/blas.tgz blas.tgz]. These sources need to be compiled. The compilation requires that you tune the make.inc file (lapack and blas) or the makefile.in (in cblas). In the compiler options, you should add the <code>-m64</code> to insure 64-bit computations. Once these libraries are ready, move them to /usr/local/lib as libblas.a, libcblas.a and liblapack.a. Move also cblas.h to /usr/local/include
* At this stage the ESTER code can be compiled if no graphical output is needed during the runs. Just download the current version of [http://ester-project.github.io/ester/download/ester-1.1.0rc3.tar.gz ester.tgz] and let's go:
```shell
ester$ mkdir local
ester$ mkdir BUILD
ester$ cd BUILD
ester/BUILD$ ../configure --prefix=/absolute_path/ester/local LDFLAGS="-L/usr/local/gfortran/lib" CXXFLAGS="-I/usr/local/include/"
ester$ make
ester$ make install
ester$ cd ../local/bin
ester$ ./ester-check-models
```
At this stage the code should run!
