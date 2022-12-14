This example is for a subcritical flow, with an influx of $4.42$ m$^2$/s prescribed at the left boundary and a flow thickness of 2 m fixed at the outlet. The example can be found in the folder:

EXAMPLES/EXAMPLE_BUMP/SUBCRITICAL

There is only one phase with constant density (1000 kg/s) and no gas or solid particles. Entrainment, erosion and deposition are neglected in this example. 
No friction is considered in this test (RHEOLOGY_FLAG=F).
On the left boundary (supercritical) the volumetric flow is fixed (hu = 10m$^2$/s), while a zero-gradient boundary conditions is prescribed for h.
On the right boundary a zero-gradient boundary conditions is prescribed for the volumetric flow rate, while flow thickness is fixed (h=2m).
A Python script is provided to create the input file for this example. 
You must provide two arguments:

1) Number of cells in the x-direction 

2) Logical for plot of initial solution (true or false)

Usage example of the script:

> ./create_example.py 200 false

Run the solver (this assumes that the example is in the original folder):

> ../../../bin/IMEX_SfloW2D

A Python script to plot the results is provided. With this script you can choose the output and the variable to plot (h,hB,B,u,v)
Usage example:

> python plot_phys.py exampleSuper_200_0024.p_2d B hB

A Python script to create an animation (mp4) of the simulation is also provided. This script plot the topography and animate the flow over it. The interval between frames in milliseconds has to be given as input.
Usage example:

> python plot_animated.py exampleSuper_200 100


The numerical solution at $t=120s$, corresponding to a steady state, is presented in the two figures below in terms of the flow free surface (orange line, top panel) and flow velocity (bottom panel). In this case, the fluid thins and accelerates as it crosses the top of the obstacle, reaching its maximum speed and minimum thickness at the crest. The free surface also decreases where the bottom slope is positive, while it increases after reaching the bottom crest. 
![image](https://raw.githubusercontent.com/wiki/demichie/IMEX_SfloW2D_v2/imgs/exampleSub_1000_0024_B.png)

![image](https://raw.githubusercontent.com/wiki/demichie/IMEX_SfloW2D_v2/imgs/exampleSub_1000_0024_u.png)



## REFERENCES

[1] Delestre, O., Lucas, C., Ksinant, P. A., Darboux, F., Laguerre, C., Vo, T. N. T., ... & Cordier, S. (2013). SWASHES: a compilation of shallow water analytic solutions for hydraulic and environmental studies. International Journal for Numerical Methods in Fluids, 72(3), 269-300.
