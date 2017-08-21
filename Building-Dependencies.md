LUMA uses the following third party libraries. In order to successfully build and run LUMA you will need to install / build the following:

# MPI #
For Windows users, LUMA has been successfully built and tested using MS-MPI v8.0.12438.0. For Linux and Mac users, LUMA has been tested with MPICH vXXXX.    

MS-MPI and the associated MS-MPI SDK (for the headers) may be installed using the installer available from the [MSDN website](https://msdn.microsoft.com/en-us/library/bb524831(v=vs.85).aspx).    

MPICH2 on Mac and Linux can be installed through your package manager.

# HDF #
LUMA has been successfully built and tested using HDF5 1.8.17. The appropriate source code can be downloaded from the [HDF Group website](https://support.hdfgroup.org/HDF5/release/obtainsrc.html). You may also need to download the dependencies SZip and ZLib to build HDF5.   

To build from source on Windows using Visual Studio, we recommend that you use CMake to generate a VS solution from the source code. SZip and ZLib should be build first and the paths of the built libraries input during the 

# VTK (Merge Tool Only) #
Although the merge tool only requires a single source file 