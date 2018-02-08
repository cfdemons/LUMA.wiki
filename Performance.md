# Performance Testing #
The scalability of LUMA v1.3 has been documented from the result of a series of tests run on the UK super-computer ARCHER. These tests established the strong and weak scaling of the fluid solver part of the software for different problem sizes. A description of the tests as well as the results are presented below. At the time of writing the latest release of LUMA is v1.7.2 which is also being tested in a similar manner. Results will be presented below when they are available.    

Timing data is recorded by LUMA using the `L_LOG_TIMINGS` flag in the `definitions.h` input file and recompiling the application. A breakdown of the time taken to conduct a time step (i.e. an update of all the cells in the lattice) is recorded and averaged on the fly for each process. The time taken to complete the MPI communication part of the loop is also recorded. The total time taken to perform a loop is then the time step time + the communication time.    

The performance of the software can then be assessed in terms of how many lattice sites (cells) are able to be updated per second. This measure is termed Million Lattice Updates Per Second (MLUPS).

## Performance of LUMA v1.3 ##
A periodic, 3D flow in a square channel of length 6 units and width and height 1 unit is used as a test case. The flow is driven by a body force and hence the forcing capability is enabled. Solid wall boundary conditions are also applied to the channel walls but the half-way bounce-back formulation is used which is the least computationally expensive.    

LUMA v1.3 insisted on having at least 2 ranks in every dimension of the MPI topology so it was not possible to simulate a suitable 1-process baseline case without switching to a serial build. The serial build removes the MPI parts of the application and hence it would not be a fair test of scaling to compare to what is essentially a different application. Instead, a single-node case is run (24-processes) as the baseline case and subsequent cases determined as binary multiples of nodes.    

### Strong Scaling (67M cells in 3D) ###
The total number of cells that can be initialised on a single node with 64GB of RAM is dictated by a resolution of 224 cells / unit length of the problem. This gives a total problem size of 67,436,544 cells on a single node. Starting with a single node, the software is run on up to 512 nodes (12,288 processes). A uniform decomposition strategy is used to ensure an equal load for each process. Strong scaling of LUMA v1.3 for a 67M cells case up to 12,288 cores is shown in Figure 1.    

[[images/performance/ARCHERStrong67M.png]]    
_Figure 1: Strong Scaling Efficiency (relative to single-node case) for LUMA v1.3 fluid solver_

### Weak Scaling (2.9M cells per process in 3D) ###
The 67M cells case from the strong scaling tests was also used to assess weak scalability of the LUMA v1.3 fluid solver. The single node (24 process) baseline case gives approximately 2.9M cells per process. We use the same uniform decomposition strategy as for the strong scaling but this time adjust the total problem size to maintain the number of cells / process within 2% of the baseline case. Figure 2 illustrates the results of the weak scaling tests up to 12,288 cores.

[[images/performance/ARCHERWeak67M.png]]    
_Figure 2: WeakScaling Efficiency (relative to single-node case) for LUMA v1.3 fluid solver_

## Performance of LUMA v1.7.2 ##
At present, new strong and weak scaling tests of the LUMA fluid solver are being performed on the ARCHER super-computer. This new test plan will also include testing the scalability of parallel FSI problems (now these capabilities are available). There are also plans to extend testing to include the scalability of the grid refinement algorithm. However, all these configurations are entirely problem dependent which makes it difficult to present a definitive picture. Tests are being design carefully to demonstrate extremes of performance given knowledge of the implementation.    

**Results will be added here in due course**
