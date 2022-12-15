This example show the simulation of a collapse of a dilute gas-particle mixture over a topography (Campi Flegrei area). The initial conditions are similar to those presented in [1], and they are prescribed with a namelist in the input file IMEX_sfloW2D.inp:


    &COLLAPSING_VOLUME_PARAMETERS
     X_COLLAPSE = 430017.0D0 ,
     Y_COLLAPSE = 4520773.0D0 ,
     R_COLLAPSE = 500.0D0 ,
     H_COLLAPSE = 400.0D0 ,
     T_COLLAPSE = 301.0D0 ,
     ALPHAS_COLLAPSE = 0.015D0 , 
     /

To run the example, unzip the topography file.

> unzip topo.zip

Once the topography file is unzipped, launch the solver:

> ../../bin/IMEX_SfloW2D

For this simulation, *.p2d output files are created (OUTPUT_PHYS_FLAG=T). If you prefer ESRI ascii files (*.asc) that can be plotted with a GIS, you should set in the input file OUTPUT_ESRI_FLAG=T. 

A script to convert *.p2d files in NetCDF4 format is provided in the UTILS folder.

First create a symbolic link of the script in this folder:

>> ln -s ../../UTILS/p2d_to_netCDF4.py .

Then, execute the python script

>> python p2d_to_netCDF4.py exampleCF.bak

The new file can be plotted with Paraview. In the UTILS finder you can find some text files describing how to have a 3D visualization of the flow with Paraview.

Here, we present a top view of flow thickness at 4 different times: 0s, 10s, 20s, and 30s.

![image](https://raw.githubusercontent.com/wiki/demichie/IMEX_SfloW2D_v2/imgs/example_CF_00s.png)
![image](https://raw.githubusercontent.com/wiki/demichie/IMEX_SfloW2D_v2/imgs/example_CF_10s.png)
![image](https://raw.githubusercontent.com/wiki/demichie/IMEX_SfloW2D_v2/imgs/example_CF_20s.png)
![image](https://raw.githubusercontent.com/wiki/demichie/IMEX_SfloW2D_v2/imgs/example_CF_30s.png)


### REFERENCES

[1] A fast, calibrated model for pyroclastic density currents kinematics and hazard
TE Ongaro, S Orsucci, F Cornolti
Journal of Volcanology and Geothermal Research 327, 257-272
