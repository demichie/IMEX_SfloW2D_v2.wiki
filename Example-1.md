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


REFERENCES

[1] Delestre, O., Lucas, C., Ksinant, P. A., Darboux, F., Laguerre, C., Vo, T. N. T., ... & Cordier, S. (2013). SWASHES: a compilation of shallow water analytic solutions for hydraulic and environmental studies. International Journal for Numerical Methods in Fluids, 72(3), 269-300.



![image](https://github.com/demichie/IMEX_SfloW2D_v2/blob/master/IMGS/exampleSuper_1000_0024_B.png)

![image](https://github.com/demichie/IMEX_SfloW2D_v2/blob/master/IMGS/exampleSuper_1000_0024_u.pdf)


As previously stated, the super-critical
conditions at the inlet are consistent with the two boundary conditions
assigned. For this simulation, as for the other simulations presented in
this section, the domain is partitioned with 1000 uniform cells, and a
linear reconstruction of the primitive variables with a minmod limiter
has been used. For this supercritical test, the solution at $t=0$ is
initialized s with a constant thickness corresponding to the inlet value
and with zero velocity. The solution at $t=120$ s, when a steady state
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

The second test case is a simulation of a sub-critical regime. In this
case an influx of $4.42$ m$^2$/s is prescribed at the left boundary,
while a flow thickness of 2 m is fixed at the outlet. It is important
here to observe that here, differently from the previous case, we cannot
prescribe both flow thickness and velocity at the inlet, because of the
subcritical condition. Also for this case, the solution in the domain is
initialized at $t=0$s with a constant thickness corresponding to the
outlet value and with zero velocity. The numerical solution at $t=120s$,
corresponding to a steady state, is presented in the bottom panel of
Fig. [\[FIG:flow_regimes1\]](#FIG:flow_regimes1){reference-type="ref"
reference="FIG:flow_regimes1"}. In this case, the fluid thins and
accelerates as it crosses the top of the obstacle, reaching its maximum
speed and minimum thickness at the crest. Accordingly with the second of
Eqs. ([\[EQ:Ri_regimes\]](#EQ:Ri_regimes){reference-type="ref"
reference="EQ:Ri_regimes"}), the free surface also decreases where the
bottom slope is positive, while it increases after reaching the bottom
crest. We can infer that, for a dilute PDC, such kind of interaction of
a subcritical flow with a ridge would result in a decreased
sedimentation rate in correspondence of the obstacle.

The interaction of a flow with an obstacle can also lead to a transition
in the flow regime (transcritical flow). If the flow is sub-critical
upstream and if it undergoes a sufficient increase in velocity and
decrease in thickness as it ascends toward the crest, a smooth
transition from sub-critical to super-critical flow can occur. This
transition is shown in the top panel of Fig.
[\[FIG:flow_regimes2\]](#FIG:flow_regimes2){reference-type="ref"
reference="FIG:flow_regimes2"}, representing the flow free surface at
$t=120s$ for a flow with an influx of $1.53$ m$^2$/s prescribed at the
left boundary and a thickness of $0.66$m fixed at the outlet, when the
flow is subcritical. In fact, when the flow becomes supercritical, no
boundary condition can be prescribed at the outlet. For this simulation,
the solution in the domain is initialized at $t=0$s with a constant free
surface corresponding to the outlet subcritical value and with zero
velocity. Under certain conditions the flow, after an initial thinning
and acceleration over the obstacle, can suddenly thicken and decelerate
in correspondence of a flow regime transition. This transition from a
rapid, super-critical flow to a slow, sub-critical flow, called
hydraulic jump, is shown in Fig.
[\[FIG:flow_regimes2\]](#FIG:flow_regimes2){reference-type="ref"
reference="FIG:flow_regimes2"}, bottom panel, representing the flow free
surface at $t=120s$ for a flow with an influx of $0.18m^2/s$ prescribed
at the left boundary and a thickness of $0.33m$ fixed at the outlet. The
steady state conditions obtained for these transonic (with and without
shock) test cases are similar to that obtained with the laboratory
experiments presented in Fig. 4a of @woods1998, which showed that the
deposit is weakly affected by the presence of the ridge and the regime
transition.

![image](./figures/exampleTrNoShock_1000_0120_B.pdf){width="8.5cm"}
![image](./figures/exampleTrNoShock_1000_0120_u.pdf){width="8.5cm"}
![image](./figures/exampleTrShock_1000_0024_B.pdf){width="8.5cm"}
![image](./figures/exampleTrShock_1000_0024_u.pdf){width="8.5cm"}
