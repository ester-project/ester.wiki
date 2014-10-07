## Prerequisites

The ESTER library depends on some external libraries that should be installed in the system, namely:

* BLAS, CBLAS and LAPACK, for matrix algebra. There are several versions available, as for example:
  * Netlib. This is the original implementation. The LAPACK library can be found at http://www.netlib.org/lapack, and already contains BLAS, but CBLAS should be downloaded separately from http://www.netlib.org/blas.
  * ATLAS (Automatically Tuned Linear Algebra Software). An implementation of LAPACK/BLAS that is automatically optimized during the compilation process. It can be found at http://math-atlas.sourceforge.net/. It contains LAPACK, BLAS and CBLAS.
  * Intel MKL. Contains an optimized version of LAPACK, BLAS and CBLAS for Intel processors. 
* PGPLOT (CPGPLOT) for graphics output (optional). It can be disabled in the Makefile (make.inc) setting the variable USE_PGPLOT=0. 

As there are some routines written in Fortran, it is also needed to link against the standard fortran libraries (libgfortran for the GNU fortran compiler and libifcore and libifport for the Intel compiler).

### A note about the performance of the code

The performance of the ESTER code depends strongly on LAPACK. To get the best results, use an optimized (and parallelized) version.

## Installation

The current version of the ESTER code can be downloaded using git from the project server by doing:

`git clone https://github.com/ester-project/ester.git`

or from the project website `http://code.google.com/p/ester-project`.

The first step is to create the file `make.inc` in the directory `src` from the two examples that are included, `make.inc.icc` and `make.inc.gcc`, for the Intel compiler and the GNU compiler respectively. After setting the appropriate values for the compilation, we must start by doing:

`ester/src$ make tables`

This will build some third-party libraries included in the distribution and initialize the tables of opacity and equation of state.

We can now build the main program by running make in the main source directory:

`ester/src$ make`

To remove intermediate files we can also do:

`ester/src$ make clean`

The main executable is located in ester/bin/. To be able to call ester without including the full path, you can include this directory in your PATH environment variable. Alternatively, you can create a symbolic link in a directory included in your PATH, for example:

`$ ln -s ~/ester/bin/ester ~/bin/ester`

In this example, we are supposing that the ESTER library is located in ~/ester and the directory ~/bin is included in the PATH. If you are interested also in making your own programs using the ESTER library, you can also do:

`$ ln -s ~/ester/bin/ester_build ~/bin/ester_build`

### Updating the code

In order to update to the last version using git, from the root directory of the ESTER distribution execute:

`ester$ git pull`

Depending on the update, sometimes we can do just:

`ester/src$ make`

from the src directory. But it is safer to clean out the previous installation using:

`ester/src$ make distclean`

and then:

`ester/src$ make tables; make`

## Checking the installation

To check the functionality of the program we are going to calculate the structure of a star using the default values for the parameters. First we calculate the structure of the corresponding 1D non-rotating star. Change to your working directory and execute:

`$ ester 1d`

Then we use the output file (by default star.out) as the starting point for the 2D calculation:

`$ ester 2d -i star.out -Omega_bk 0.5`

## Using the library

The ESTER code can be used as a C++ library. We just have to add the following line at the beginning of our C++ program:

`#include "ester.h"`

The main library is created in ester/lib/libester.so and the header files are in ester/include.

To facilitate the process of compiling and linking against the library and all its dependencies, we provide an automatically generated script ester/bin/ester_build so, all you have to do is

`$ ester_build your_cpp_program.cpp -o your_executable`
