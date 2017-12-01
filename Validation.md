Validation of the LUMA solver, including its FSI capabilities has been performed for a number of cases and compared to available data in the literature. Available validation results are summarised below.

# Flow past a circular cylinder #
The flow past a circular cylinder at ![2<Re<160] is simulated using LUMA v1.4.0. Drag and lift values over the cylinder are computed by LUMA with coefficients, ![Cl] and ![Cd] as well as the pressure coefficient over the cylinder surface calculated in post-processing. Results are compared to the set of experiments presented by Park and Kwon [1].    

## Problem Setup ##
Consider a two dimensional cylinder of diameter ![L] located at the centre of a square ![50Lx50L] computational domain. Freestream velocity boundary conditions are used on all domain edges with a value set to ![U_LBinf=0.1]. The cylinder boundary uses the bounce-back boundary condition. The computational domain is shown in Figure 1.    

INSERT FIGURES 1    

## LUMA Configuration ##
The table below presents the primary setup configuration in non-dimensional units as used in the definitions file.

| Parameter           | Value   |
|---------------------|---------|
| L_DIMS              | 2       |
| L_RESOLUTION        | 8       |
| L_TIMESTEP          | 0.0125  |
| L_BX                | 50      |
| L_BY                | 50      |
| L_RE                | 2-160   |
| L_GEOMETRY_FILE     | defined |
| L_INLET_ON          | defined |
| L_FREESTREAM_TUNNEL | defined |
| L_NUM_LEVELS        | 4       |    

## Results ##
The validation of pressure coefficient around a cylinder is based on [1] who present pressure coefficient for ![2<Re<160]. We also compare to the results of Dennis and Chang [2] for ![5<Re<40] and Norberg [3] at ![Re=130]. Surface pressure coefficient is calculated at cylinder surface between 0 and 180 degrees as    
![Cp formula]    
Figure 2a and 2b present the surface pressure coefficient computed with LUMA compared with Park [1]. Figure 2a considers ![5<Re<40] while Figure 2b shows ![60<Re<160].  At low ![Re] it is possible to see good qualitative results, but as soon as ![Re] increase  quantitative results improve considerably obtaining identical values to the reference.    

INSERT FIGURES 2a and 2b   

The pressure coefficient at the base ![C_pB] and stagnation ![C_pS] points. Results were compare with Park[1], Dennis [2], Williamson and Roshko [3], Norberg [4] and Henderson[5]. In all cases LUMA achieves excellent results as indicated in Figure 3.

INSERT FIGURE 3

Figure 4 shows a comparison of drag coefficient for ![2<Re<160] and Strouhal number. In both cases, good agreement with the literature is obtained.

INSERT figure 4    
 
Figure 5 compares the length of time average separation bubble. Again, the results from LUMA are in excellent agreement with the reference results.

INSERT FIGURE 5

## References ##
[1] J. PARK, K. KWON, AND H. CHOI, Numerical solutions of ﬂow past a circular cylinder at Reynolds numbers up to 160, KSME International Journal, 12 (1998), pp. 1200–1205.    
[2] S. C. R. DENNIS AND G.-Z. CHANG, Numerical solutions for steady ﬂow past a circular Cylinder at Reynolds numbers up to 100, Journal of Fluid Mechanics, 42 (2006), p. 471.    
[3] WILLIAMSON AND ROSHKO, Vortex formation in the wake of an oscillating cylinder, Journal of Fluids and Structures, 2 (1988), pp. 355–381.    
[4] C. NORBERG, An experimental investigation of the ﬂow around a circular cylinder: inﬂuence of aspect ratio, Journal of Fluid Mechanics, 258 (1994), pp. 287–316.    
[5] R. D. HENDERSON, Details of the drag curve near the onset of vortex shedding, Physics of Fluids, 7 (1995), pp. 2102–2104.    

***

# Flow past a flat plate #
A similar investigation to the previous case can be conducted for an inclined flat plate in 2D. The problem presented by Tiara and Colonius [1] is simulated using LUMA v1.4.0.

## Problem Setup ##
We consider a ![20Lx20L] computational domain with the same boundary conditions as the previous case. This time the freestream velocity is set to ![U_LBinf=0.05]. The flat plate is also treated as bounce back boundary condition and angles of incident of ![0<a<60]. The computational domain is shown in Figure 1.

INSERT FIGURE 1    

## LUMA Configuration ##
The table below presents the primary setup configuration in non-dimensional units as used in the definitions file.

| Parameter           | Value   |
|---------------------|---------|
| L_DIMS              | 2       |
| L_RESOLUTION        | 8       |
| L_TIMESTEP          | 0.0625  |
| L_BX                | 20      |
| L_BY                | 20      |
| L_RE                | 300     |
| L_GEOMETRY_FILE     | defined |
| L_INLET_ON          | defined |
| L_FREESTREAM_TUNNEL | defined |
| L_NUM_LEVELS        | 4       |   

## Results ##
Figure 2 presents the drag and lift coefficient for the flat plate at different angles of incidence and results are compared with [1] showing excellent agreement.

INSERT FIGURE 2

## References ##
[1] TAIRA, K., & COLONIUS, T. (2009). Three-dimensional flows around low-aspect-ratio flat-plate wings at low Reynolds numbers. Journal of Fluid Mechanics, 623, 187-207. doi:10.1017/S0022112008005314

***

# Case 2 #

# Case 3 #

[2<Re<160]: http://chart.apis.google.com/chart?cht=tx&chl=2<Re<160
[Cl]: http://chart.apis.google.com/chart?cht=tx&chl=C_l
[Cd]: http://chart.apis.google.com/chart?cht=tx&chl=C_d
[L]: http://chart.apis.google.com/chart?cht=tx&chl=L
[50Lx50L]: http://chart.apis.google.com/chart?cht=tx&chl=50L\times50L
[U_LBinf=0.1]: http://chart.apis.google.com/chart?cht=tx&chl=U_{LB\infty}=0.1
[2<Re<160]: http://chart.apis.google.com/chart?cht=tx&chl=2<Re<160
[5<Re<40]: http://chart.apis.google.com/chart?cht=tx&chl=5<Re<40
[Re=130]: http://chart.apis.google.com/chart?cht=tx&chl=Re=130
[Cp formula]: http://chart.apis.google.com/chart?cht=tx&chl=\\frac{P-P_\infty}{\frac{1}{2}\rho u_\infty}
[60<Re<160]: http://chart.apis.google.com/chart?cht=tx&chl=60<Re<160
[Re]: http://chart.apis.google.com/chart?cht=tx&chl=Re
[C_pB]: http://chart.apis.google.com/chart?cht=tx&chl=C_{pB}
[C_pS]: http://chart.apis.google.com/chart?cht=tx&chl=C_{pS}
[20Lx20L]: http://chart.apis.google.com/chart?cht=tx&chl=20L\times20L
[U_LBinf=0.05]: http://chart.apis.google.com/chart?cht=tx&chl=U_{LB\infty}=0.05
[0<a<60]: http://chart.apis.google.com/chart?cht=tx&chl=0<\alpha<60