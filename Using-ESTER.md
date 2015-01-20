# Installing
You can install ESTER either from the [github repository](#from-the-github-repository) or from a [source archive](#from-a-source-archive).

## From the github repository
Clone the repository with:
```shell
$ git clone https://github.com/ester-project/ester.git
```
This will create a directory named ester that contains the source code of ESTER.
Go to this directory and run the `bootstrap` script to create the configure.

```shell
$ cd ester
ester$ ./boostrap
```
The bootstrap script requires `libtool`, `autoconf (>=2.59)` and `automake (>=1.9)` to be installed on your system.

After this the `configure` script will be created and you can follow the instructions in the to [configure an ESTER build](#configure).

## From a source archive
Extract the archive, for example with:

```shell
$ tar xvzf ester-1.0.108.tar.gz
```

and enter the top source directory:

```shell
$ cd ester-1.0.108
```
Then, can the proceed to the next step: [configure an ESTER build](#configure).

## Configure
The `configure` script is responsible for detecting you environment (compilers and libraries) and creating the Makefiles accordingly.

It is preferred to build ESTER in a dedicated directory: create a directory, enter it, then run the `configure` script by specifying the path to it:
```shell
ester$ mkdir BUILD
ester$ cd BUILD
ester/BUILD$ ../configure
```

You can use the following variables to tune you ESTER installation:
* **`CXX`**: the C++ compiler to use
* **`FC`**: the Fortran compiler
* **`LIBS`**: libraries to link with (this can be used to select the BLAS and LAPACK implementation of your choice)
* **`CXXFLAGS`**: flags for the C++ compiler
* **`LDFLAGS`**: flags for the linker

The following options can enable or disable some ESTER's features:
* **`--enable-hdf5`**: enabled HDF5 support (default disabled)
* **`--disable-pgplot`**: disable PGPLOT support (default enabled, unless libpgplot is not detected)
* **`--prefix=/some/directory`**: install ESTER binaries and library in `/some/directory` (default is `/usr/local`)

Here is an example of configure ESTER to be installed in the `local` directory of you home directory using Intel compilers:
```shell
ester/BUILD$ ../configure --prefix=$HOME/local CXX=icpc FC=ifort
```

## Installing
To compile and install ESTER you can run `make` and `make install`:
```shell
ester/BUILD$ make
ester/BUILD$ make install
```
`make install` is optional, it will copy ESTER's libraries and binaries into the directory you specified with `--prefix`.

You can add the directory `$prefix/bin` to you environment variable `PATH` to be able to launch `ester` without the full path to the binary (replace `$prefix` with the directory you used during configure).

## Updating the code
If you installed ESTER from the github repository, getting the latest version of
the code is as simple as running:
```shell
ester$ git pull
```
from any subdirectory of `ester`. And you can compile the new version directly
with `make install` from the directory where you configured your installation. 
For instance from the `BUILD directory`:
```shell
ester$ cd BUILD
ester/BUILD $ make install
```
## Checking the Installation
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

This will create a file called `star.out` that contains the model for this star:

```shell
/tmp/ester-models$ ls 
star.out
```
We can use this model as the starting point for the calculation of  2D rotating
star:
```shell
/tmp/ester-models$ ester 2d -i star.out -Omega_bk 0.5
```
The `-i` option specify the input model, while `-Omega_bk` provides the
rotation velocity as a fraction of the break-up velocity.

# Running ESTER:
```shell
$ ester <command> <options>
/tmp/ester-models$ ester 1d
```

Command list:
* **`1d`**
* **`2d`**
* **`info`**
