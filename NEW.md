The model is based on the Saint-Venant equations
[@pudasaini2007avalanche; @toro2013riemann], coupled with source terms
describing the entrainment/loss of mass and the friction, and enriched
with an energy equation and with transport equations for different flow
phases/components. In fact, we assume that the flow is a homogeneous
mixture of a multi-component gas phase (air and water vapour) and solid
phases. The density of the mixture <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/2441498119ff39c002484ec46bcc00c2.svg?invert_in_darkmode" align=middle width=72.36314085pt height=24.65753399999998pt/> is defined here in
terms of the volumetric fractions <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/2ab389cb57754dc7b3e7adb3765c4d33.svg?invert_in_darkmode" align=middle width=24.693812549999986pt height=14.15524440000002pt/> and densities
<img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/f408eda12ebda0a37886551f0507fdbc.svg?invert_in_darkmode" align=middle width=22.67704889999999pt height=14.15524440000002pt/> of the components:
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/4f950da2d4a9903fd28a85e21edd719f.svg?invert_in_darkmode" align=middle width=270.0458706pt height=46.72390305pt/></p>
where the subscript <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/44bc9d542a92714cac84e01cbbb7fd61.svg?invert_in_darkmode" align=middle width=8.68915409999999pt height=14.15524440000002pt/> denotes the air component, the subscript <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/7a507246a489fe31572eca597e3fc407.svg?invert_in_darkmode" align=middle width=20.76870674999999pt height=14.15524440000002pt/>
denotes the water vapour component, and the subscript <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/4469a2aa8e2a0e9b63ba3b43023aeeeb.svg?invert_in_darkmode" align=middle width=17.86441964999999pt height=14.15524440000002pt/> denote
the class <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/7b721b3e5bb9905a01c275943bd7487c.svg?invert_in_darkmode" align=middle width=95.42701244999998pt height=21.68300969999999pt/> of the solid phases. Each solid class is
characterized by its diameter <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/55f530357abc2e94d69dfc097eac3b36.svg?invert_in_darkmode" align=middle width=18.71490389999999pt height=22.831056599999986pt/>, density <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/142de621cd1fac8f0e53f3345b2669ca.svg?invert_in_darkmode" align=middle width=28.76632934999999pt height=14.15524440000002pt/>, and
specific heat <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/e388ff4eae2cf3bab83c71c33ad8a7db.svg?invert_in_darkmode" align=middle width=32.016293099999984pt height=22.465723500000017pt/>.

Equations are written in global Cartesian coordinates, with <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/332cc365a4987aacce0ead01b8bdcc0b.svg?invert_in_darkmode" align=middle width=9.39498779999999pt height=14.15524440000002pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/deceeaf6940a8c7a5a02373728002b0f.svg?invert_in_darkmode" align=middle width=8.649225749999989pt height=14.15524440000002pt/>
orthogonal to the <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/7dac0fe521d8ae16e7f941cb0d5e8168.svg?invert_in_darkmode" align=middle width=21.15305279999999pt height=19.1781018pt/>axis, parallel to gravitational acceleration
<img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/0e13b69e847eb6aca401b51a74aaa6f0.svg?invert_in_darkmode" align=middle width=83.89818029999999pt height=24.65753399999998pt/>. We denote the flow thickness (parallel to the
vertical <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/7dac0fe521d8ae16e7f941cb0d5e8168.svg?invert_in_darkmode" align=middle width=21.15305279999999pt height=19.1781018pt/>axis) with <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/6a9bf9bada5c9283b6ff7a8dfb83668c.svg?invert_in_darkmode" align=middle width=60.848605949999985pt height=24.65753399999998pt/> and the horizontal components of the
flow velocity with <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/b59ad9eaec3ce3f84aa2b6480767f69d.svg?invert_in_darkmode" align=middle width=60.78776384999999pt height=24.65753399999998pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/68d97e593fbfb2255e343f5d95d422a1.svg?invert_in_darkmode" align=middle width=59.93533259999998pt height=24.65753399999998pt/> (averaged over the vertical
flow thickness). The flow moves over a topography <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/4444be3efd373cec80206db5ef14bf73.svg?invert_in_darkmode" align=middle width=64.67089529999998pt height=24.65753399999998pt/>, and we
allow the topography to change with time (for example by particle
sedimentation).

Conservation of mass for the flow writes in the following way:
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/732c11250ef0bc816df641047bc2aba9.svg?invert_in_darkmode" align=middle width=503.0579598pt height=46.72390305pt/></p>
where <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/d274a1b1fe29275fca8ae71bff90a90e.svg?invert_in_darkmode" align=middle width=19.81396724999999pt height=22.465723500000017pt/> is the volumetric rate of deposition of solid particles,
<img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/ace23fa31b1935454875d5ff43d3df35.svg?invert_in_darkmode" align=middle width=19.265101349999988pt height=22.465723500000017pt/> is the volumetric air entrainment rate from the atmosphere, and
<img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/f62b9ee6c7be4dc8150f2847efbf0b57.svg?invert_in_darkmode" align=middle width=28.942278749999986pt height=22.465723500000017pt/> is the volumetric water vapour entrainment, which could occur
for flows over water basins (sea or lakes). All these rates are defined
per unit surface area, and thus they have units <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/c309121ae8c1ea7488f82d4726d11983.svg?invert_in_darkmode" align=middle width=38.965147649999984pt height=26.76175259999998pt/>. We assume
that the density <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/4e34122c6846fa2dcd7fce76f8cad57c.svg?invert_in_darkmode" align=middle width=25.30644434999999pt height=27.91243950000002pt/> of water vapour ingested into the flow is
not that corresponding to flow temperature, but at boiling temperature.

Introducing the notation <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/ac31c2a831e69e0608b9e2cc6c98249e.svg?invert_in_darkmode" align=middle width=12.220319099999992pt height=24.7161288pt/> for the reduced gravity
<img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/1fb7f989df6f13da9319aa4e644b83a7.svg?invert_in_darkmode" align=middle width=152.04099899999997pt height=24.7161288pt/>, the equations for momentum
components are:

<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/b094ed3012b01176c24bd90ce45c6c8c.svg?invert_in_darkmode" align=middle width=652.61245005pt height=46.72390305pt/></p>

<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/c5709b4da64814159febc01d18279752.svg?invert_in_darkmode" align=middle width=649.68036705pt height=46.72390305pt/></p>

Please note that there are no terms associated with air and water vapour
entrainment, because they do not carry any horizontal momentum into the
flow.

Density of the mixture gas components changes with temperature, and flow
temperature <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/2f118ee06d05f3c2d98361d9c30e38ce.svg?invert_in_darkmode" align=middle width=11.889314249999991pt height=22.465723500000017pt/> changes with entrainment of external air and solid
particles eroded from the underlying terrain. In addition, part of the
thermal energy of particles lost when the current travels over water
produces steam which can be entrained in the flow. For this reason, with
respect to the classical incompressible shallow water equations, we also
model the total energy budget of the flow, by solving the following
equation for the total mixture specific energy ( sum of internal and
kinetic specific energies): <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/3f1ab6099a3e3aa2529821e5fc454e15.svg?invert_in_darkmode" align=middle width=596.6549424pt height=193.026042pt/></p>
where <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/e835ae6182f5ee4444b7f209f91df314.svg?invert_in_darkmode" align=middle width=18.73711124999999pt height=22.465723500000017pt/> is the mass averaged specific heat of the mixture,
<img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/e388ff4eae2cf3bab83c71c33ad8a7db.svg?invert_in_darkmode" align=middle width=32.016293099999984pt height=22.465723500000017pt/>, <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/22855e24c86e4999797fdb82dc83ddfd.svg?invert_in_darkmode" align=middle width=18.879232349999988pt height=22.465723500000017pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/fb234461ea715fd2e0865ecc0da0c546.svg?invert_in_darkmode" align=middle width=28.556409749999986pt height=22.465723500000017pt/> are the specific heats of solid, air and
water vapour, respectively, and <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/36de745fa7f3d72a9febe24061f2d589.svg?invert_in_darkmode" align=middle width=16.736568749999993pt height=22.465723500000017pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/935d677c544299dae9ded1e15af2bcf1.svg?invert_in_darkmode" align=middle width=15.38702384999999pt height=22.465723500000017pt/> are the atmospheric
air and water vapour temperatures before entrainment. In this equation,
heat transfer by thermal conduction is neglected, as well as thermal
radiation. We also remark that we do not consider heating associated
with friction forces. This term can be important for some application
where viscous forces are particularly large, for example lava flows, but
are negligible for the applications presented in this work. The full
derivation of the energy equation is presented in Appendix A2.

It is worth to note that the design of conservative and stable numerical
schemes for the solution of Eqs.
([\[Eq:rhomass_cons\]](#Eq:rhomass_cons){reference-type="ref"
reference="Eq:rhomass_cons"}-[\[Eq:energy_cons\]](#Eq:energy_cons){reference-type="ref"
reference="Eq:energy_cons"}) is not an easy task. This is because the
numerical solution of mass and momentum equations, even when this
quantities are conserved, does not necessarily result in an accurate
description of the mechanical energy balance of the shallow water system
[@fjordholm2011well; @murillo2013energy]. This can lead to numerical
errors associated with the mixture temperature obtained from the total
mixture specific energy and the kinetic energy computed from mass and
momentum equations. For this reason in some cases, instead of the full
energy equation as presented above, it is preferable to solve a simpler
transport equation for the specific thermal energy <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/fc0c37debb4d23ef5b74f9523682f4b1.svg?invert_in_darkmode" align=middle width=31.44833999999999pt height=22.465723500000017pt/>:
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/2df1f211e0477e0b08bbe0412c88c332.svg?invert_in_darkmode" align=middle width=387.4418064pt height=118.25290454999998pt/></p>
It is also worth to note that the numerical solution of Eqs.
([\[Eq:rhomass_cons\]](#Eq:rhomass_cons){reference-type="ref"
reference="Eq:rhomass_cons"}-[\[Eq:yrhomom_cons\]](#Eq:yrhomom_cons){reference-type="ref"
reference="Eq:yrhomom_cons"},[\[Eq:temp_cons\]](#Eq:temp_cons){reference-type="ref"
reference="Eq:temp_cons"}) does not guarantee that the total energy is
conserved. In the following, for the seek of simplicity, we will use the
temperature equation when writing the system of equations in a more
compact form and in the description of the numerical schemes.

Additional transport equations for the mass of <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/10ed8b6dc2bb8c0c4b720daeaeeca66b.svg?invert_in_darkmode" align=middle width=16.07124749999999pt height=14.15524440000002pt/> solid classes and
the water vapour are also considered: <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/feb5188b53099d46502cc95ea7639178.svg?invert_in_darkmode" align=middle width=564.71433975pt height=37.9216761pt/></p>

<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/1bbf25c464e5a7f8bcd6f7811d06fb70.svg?invert_in_darkmode" align=middle width=396.2067747pt height=37.9216761pt/></p>

Finally, the following equation describes the temporal evolution of the
topography: <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/b8431459fd384f1a2554bcc5f2193972.svg?invert_in_darkmode" align=middle width=117.27546600000001pt height=46.72390305pt/></p>

Introducing the vector of conservative variables <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/4454bcbce90b505e7796c5117de884fc.svg?invert_in_darkmode" align=middle width=292.4003082pt height=167.67291419999998pt/></p> it is possible to write the transport
equations in the compact form: <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/af5db9d72de1797ec3961e8ee1ab44ef.svg?invert_in_darkmode" align=middle width=358.33415475pt height=17.031940199999998pt/></p>
where the fluxes <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/1cb505b2731cf6950498bd5faee25f4f.svg?invert_in_darkmode" align=middle width=11.89491104999999pt height=22.55708729999998pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/61ccc6d099c3b104d8de703a10b20230.svg?invert_in_darkmode" align=middle width=14.20083224999999pt height=22.55708729999998pt/> are
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/3147f67ee6b41f1141c2486ad6d5aba3.svg?invert_in_darkmode" align=middle width=465.7442856pt height=167.67291419999998pt/></p> the source terms <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/fac0bac794b33c4e87012b9f8403cb87.svg?invert_in_darkmode" align=middle width=17.94970814999999pt height=22.55708729999998pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/b412aa2952d69f5bc16f34d51ef7e117.svg?invert_in_darkmode" align=middle width=17.94970814999999pt height=22.55708729999998pt/> associated
with the topography/gravitational and friction forces are
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/49bdef6fd3aaf07034ce7961f28308d7.svg?invert_in_darkmode" align=middle width=334.05451035pt height=147.9466857pt/></p>

and the source term <img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/1841c2585e871dd680ef57ce551cfee7.svg?invert_in_darkmode" align=middle width=17.94970814999999pt height=22.55708729999998pt/> associated with deposition and
entrainment is <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D_v2.wiki/master/svgs/1f67dae54902440dbc9b7cf4cddb185d.svg?invert_in_darkmode" align=middle width=391.9207644pt height=168.93715244999999pt/></p>

The model described by the equations above generalize that presented in
@de2019imex_sflow2d for granular flows, where the mixture was treated as
a single-phase granular fluid. In fact, by neglecting deposition and
entrainment terms and the equation for water-vapour, the gas-particle
mixture behaves as an homogeneous phase with constant density and
temperature. In addition, if we use the Voellmy-Salm friction rheology,
the system of equations becomes equivalent to that presented in
@de2019imex_sflow2d. Here, with opportune choices of the friction terms
and the constitutive equations, we can apply the model to a wider range
of geophysical flows. In particular, in the following sections, we
present several applications of the model to the simulation of the
propagation of turbulent, dilute pyroclastic currents.
