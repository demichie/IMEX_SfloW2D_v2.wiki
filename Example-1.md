The first test case we present is a flow where an influx from the left
with $h=1$ m and $u=10$ m/s, resulting in a super-critical regime
($Ri<10^{-2}$), are prescribed. The example can be found in the folder:

EXAMPLES/EXAMPLE_BUMP/SUPERCRITICAL

This example simulate a supercritical flow over a bump. The Richardson number is small (<10^-2), resulting in minor changes to flow thickness when the bump is reached.
There is only one phase with constant density (1.D3 kg/s) and no gas. Entrainment, erosion and deposition are neglected in this example. 
No friction is considered in this test (RHEOLOGY_FLAG=F).
On the left boundary (supercritical) the volumetric flow and flow thickness are fixed: hu = 10.0m^2/s,  h = 1m.
On the right boundary (still supercritical) zero gradient boundary conditions are prescribed.
A Python script is provided to create the input file for this example. 
Please provide three arguments:

1) Number of cells in the x-direction 

2) Flow temperature (Kelvin)

3) Logical for plot of initial solution (true or false)

Usage example of the script:

>> ./create_example.py 200 300 false

Run the solver (this assumes that the example is in the original folder):

>> ../../../bin/IMEX_SfloW2D

A Python script to plot the results is provided. With this script you can choose the output and the variable to plot (h,hB,B,u,v)
Usage example:

>> python plot_phys.py exampleSuper_200_0024.p_2d B hB

A Python script to create an animation (mp4) of the simulation is also provided. This script plot the topography and animate the flow over it. The interval between frames in milliseconds has to be given as input.
Usage example:

>> python plot_animated.py exampleSuper_200 100


The solution at $t=120$ s, when a steady state
is reached, is presented in the top panel of Fig.
[\[FIG:flow_regimes1\]](#FIG:flow_regimes1){reference-type="ref"
reference="FIG:flow_regimes1"} in terms of the flow free surface (orange
line, left panel) and flow velocity (right panel). In this
super-critical conditions, the fluid thickens and slows as it passes
over the top of the obstacle, and it reaches its minimum speed at the
crest ($x=10$m). The slope of the free surface follows the slope of the
obstacle, increasing before the crest and then decreasing in elevation.
The higher the Richardson number, the smaller the effect of topography
changes on flow thickness and on velocity, with the free surface
mimicking the slope of the topography. For this simulation we are not
considering any deposition of solid particles, but we can expect that,
in correspondence to the decrease in velocity over the obstacle,
deposition rate would increase for supercritical flows, leaving a
thicker deposit than would occur over a flat terrain.

![image](https://github.com/demichie/IMEX_SfloW2D_v2/blob/master/IMGS/exampleSuper_1000_0024_B.png)

![image](https://github.com/demichie/IMEX_SfloW2D_v2/blob/master/IMGS/exampleSuper_1000_0024_u.png)



###REFERENCES

[1] Delestre, O., Lucas, C., Ksinant, P. A., Darboux, F., Laguerre, C., Vo, T. N. T., ... & Cordier, S. (2013). SWASHES: a compilation of shallow water analytic solutions for hydraulic and environmental studies. International Journal for Numerical Methods in Fluids, 72(3), 269-300.
