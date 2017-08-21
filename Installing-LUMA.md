# Before You Start #
As LUMA is written in C++, you need to make sure you have a C++ compiler and implementation installed. The compiler must be capable of supporting the C++11 standard.    

# Dependencies #
Before building LUMA you first need to build the dependencies following [[this guide|Building Dependencies]].    

# Building LUMA #
Once you have the dependencies built, you will need to make a note of the location of the relevant header files and library files. These paths will be required to allow LUMA to include and link to the dependencies you have just built.

## Windows Users ##

## Mac Users ##

## Linux Users ##

# Building the Merge Tool #
The `h5mgm` merge tool is a post-processor that takes the multi-grid HDF output from LUMA and converts this data into a time-series of VTU mesh files readable into Paraview. A guide to building the merge tool is available [[here|Merge Tool]].

