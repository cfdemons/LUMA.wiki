LUMA uses the following third party libraries. In order to successfully build and run LUMA you will need to install / build the following:

# MPI #
For Windows users, LUMA has been successfully built and tested using MS-MPI v8.0.12438.0. For Linux and Mac users, LUMA has been tested with MPICH v3.2 and OpenMPI v1.6.    

## Windows ##
MS-MPI and the associated MS-MPI SDK (for the headers) may be installed using the installer available from the [MSDN website](https://msdn.microsoft.com/en-us/library/bb524831(v=vs.85).aspx).    

## Mac and Linux ##
MPICH on Mac and Linux can be installed through your package manager. On Ubuntu 14.04 we recommend Apt and to install MPICH 3.2 using the following command:    

```
sudo apt-get install mpich
```

# HDF #
LUMA has been successfully built and tested using HDF5 1.8.17. The appropriate source code can be downloaded from the [HDF Group website](https://support.hdfgroup.org/HDF5/release/obtainsrc.html). You may also need to download the dependencies SZip and ZLib to build HDF5.   
**Note: LUMA uses parallel HDF5 I/O which relies on MPI I/O. You must build MPI first to allow HDF5 to build correctly.**    

## Windows ##
To build from source on Windows using Visual Studio, we recommend that you use CMake to generate a VS solution from the source code. SZip and ZLib should be build first and the paths of the built libraries input during the CMake configure step.    

**Note: You must enable the `HDF5_ENABLE_PARALLEL` flag in the CMake configuration to build the parallel version of HDF5 otherwise LUMA will not build when compiling a parallel case.**    

## Mac and Linux ##
You can install parallel HDF5, pre-built binaries using your package manager. For Apt on Ubuntu 14.04 use:    

```
sudo apt-get install libhdf5-mpich-dev
```

# VTK (Merge Tool Only) #
The merge tool requires VTK to be built and executed. The source code can be obtained from the [VTK website](http://www.vtk.org/download/).

## Windows ##
As before, build VTK using CMake and Visual Studio. You will need to update your system `PATH` variable with the path to the VTK `*.dlls` to avoid "*.dll is missing" errors when running the merge tool.

## Mac and Linux ##
*TODO: Add instructions here*

# LAPACK #
The FEM solver utilises numerical recipes implemented in LAPACK. LUMA has been tested successfully using LAPACK v3.6.0.

## Windows ##
LAPACK methods are implemented in Fortran and hence must be built using a Fortran compiler. To build LAPACK without relying on a commercial compiler we recommend using MinGW which is a free Windows port of some of the GNU tools. This provides the GNU Fortran compiler for compiling LAPACK. Follow the steps below to build LAPACK using MinGW and CMake.    

1. Install MinGW-w64 -- we have tested with v5.0.2 (GCC 7.0.1).    
2. Downloaded LAPACK source.    
3. Added environment variable pointing to MinGW-W64 binary folder and add to ```PATH``` variable in Windows -- this allows LUMA to link to runtime MinGW DLLs.    
4. In CMake, select generator as ```MinGW Makefiles``` rather than VS 2015 and select ```specify native compilers``` radio button.    
5. Select native compilers from the MinGW binary directory for C, C++ and Fortran (e.g. gcc, g++ and gfortran) and configure.    
6. Check ```BUILD_SHARED_LIBS``` and ```CMAKE_GNUtoMS``` and reconfigure.    
7. Generate build files with CMake.    
8. Open a PowerShell/CMD window in the build directory and run ```mingw32-make.exe``` (equivalent of running ```make``` in Linux environment) to build LAPACK.    

## Mac and Linux ##
*TODO: Add instructions here*

# Build LUMA #
Once you have built the dependencies, you can continue [[building LUMA|Installing LUMA#building-luma]].