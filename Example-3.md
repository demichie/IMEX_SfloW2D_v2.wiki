This example is a simulation of a supercritical radial flux source on a flat topography. This example is aimed at reproducing the results of Engwell at al. [2], Figure 3. 

The example can be found in the folder:

EXAMPLES/EXAMPLE_ENGWELL2016

For this example particles sedimentation and air entrainment are modeled (settling_flag=T, entrainment_flag=T), and a simple friction model, as described in [1], is used.

Please note that for this kind of inlet an initial supercritical regime (Ri<1) is required, because no characteristic speed should travel upstream.

A Python script (create_example.py) is provided to create the input file for this example with the desired source conditions(required package: numpy). 

You have to provide six arguments to the Python script:

1) Number of cells in the x-direction

2) Source radius (>0, in meters)

3) Initial thickness (>0, in meters)

4) Initial temperature (>0, in Kelvin)

5) Initial Richardson number (<1)

6) Solid volume fraction (0,1)



Usage example of the script:

>> python create_example.py 200 2000 2000 900 0.9 0.8

Once the input file (IMEX_SfloW2D.inp) is created, launch the solver:

>> ../../bin/IMEX_SfloW2D

### Visualization and postprocessing

A script to convert the output of the model in NetCDF4 format is provided in the UTILS folder.

First create a simbolic link of the script in this folder:

>> ln -s ../../UTILS/p2d_to_netCDF4.py .

Then, execute the python script

>> python p2d_to_netCDF4.py example_SE2016.bak

The new file can be plotted with Paraview.

The solution at t=200s for a supercritical flow with initial Ri=0.1 is shown in the figure below. The solution is computed only for the cells of the computational domain outside (fully or partially) $R=2000$ m. The color of the free surface on the left panel represents flow thickness. The plots of thickness and velocity along a radial section are shown in the right panels. 

![image](https://raw.githubusercontent.com/wiki/demichie/IMEX_SfloW2D_v2/imgs/exampleSuper_1000_0024_B.png)


### REFERENCES

[1] Bursik, M. I. & Woods, A. W. The dynamics and thermodynamics of large ash flows. Bulletin of Volcanology, 1996, 58, 175-193 

[2] Engwell, S.L., de' Michieli Vitturi, M. Esposti Ongaro, T,. and Neri, A. Insights into the formation and dynamics of coignimbrite plumes from one-dimensional models. Journal of Geophysical Research: Solid Earth 2016, 121 (6), 4211–4231

