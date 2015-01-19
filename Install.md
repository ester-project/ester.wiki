### From the github repository
Clone the repository with:
```shell
$ git clone https://github.com/ester-project/ester.git
```
This will create a directory ester that will contain the source code of ESTER.

Go to this directory and run the `bootstrap` script to create the configure.

```shell
$ cd ester
ester$ ./boostrap
```
The bootstrap script requires `libtool`, `autoconf` and `automake` to be installed on your system.

After this the `configure` script will be created and you can follow the instructions in the instructions to  [configure an ESTER build](#configure).

### From a source archive:
Extract the archive, for example with:

```shell
$ tar xvzf ester-1.0.108.tar.gz
```

and enter the top source directory:

```shell
$ cd ester-1.0.108
```
You can the proceed to the next step: [configure an ESTER build](#configure).

### Configure:
The `configure` script is responsible for detecting you environment (compilers and libraries) and creating the Makefiles accordingly.

It is preferred to build ESTER in a dedicated directory: create a directory, and enter it, then run the `configure` script specifying the path to it:
```shell
ester$ mkdir BUILD
ester/BUILD$ cd BUILD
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
* **`--prefix=/some/directory`**: install ESTER binaries and library in `/some/directory`

Here is an example of configure to install ESTER in the `local` of you home directory using Intel compilers:
```shell
ester/BUILD$ ../configure --prefix=$HOME/local CXX=icpc FC=ifort
```

### Installing
To compile and install ESTER you can run `make` and `make install`:
```shell
ester/BUILD$ make
ester/BUILD$ make install
```
`make install` is optional, it will copy ESTER's libraries and binaries into the directory you specified with `--prefix`.