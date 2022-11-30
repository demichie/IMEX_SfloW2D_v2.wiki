The model is based on the Saint-Venant equations
[@pudasaini2007avalanche; @toro2013riemann], coupled with source terms
describing the entrainment/loss of mass and the friction, and enriched
with an energy equation and with transport equations for different flow
phases/components. In fact, we assume that the flow is a homogeneous
mixture of a multi-component gas phase (air and water vapour) and solid
phases. The density of the mixture $\rho_m(x,y,t)$ is defined here in
terms of the volumetric fractions $\alpha_{(\cdot)}$ and densities
$\rho_{(\cdot)}$ of the components:
$$\rho_m = \alpha_a \rho_a + \alpha_{wv} \rho_{wv} + \sum_{i_s=1}^{n_s} \alpha_{s,i_s} \rho_{s,i_s},$$
where the subscript $a$ denotes the air component, the subscript $wv$
denotes the water vapour component, and the subscript $s_{i_s}$ denote
the class $i_s=1,\dots,n_s$ of the solid phases. Each solid class is
characterized by its diameter $d_{i_s}$, density $\rho_{s,i_s}$, and
specific heat $C_{s,i_s}$.

Equations are written in global Cartesian coordinates, with $x$ and $y$
orthogonal to the $z-$axis, parallel to gravitational acceleration
$\mathbf{g}=(0,0,g)$. We denote the flow thickness (parallel to the
vertical $z-$axis) with $h(x,y,t)$ and the horizontal components of the
flow velocity with $u(x,y,t)$ and $v(x,y,t)$ (averaged over the vertical
flow thickness). The flow moves over a topography $B(x,y,t)$, and we
allow the topography to change with time (for example by particle
sedimentation).

Conservation of mass for the flow writes in the following way:
$$\label{Eq:rhomass_cons}
\frac{\partial \rho_m h}{\partial t} + \frac{\partial \left( \rho_m hu \right)}{\partial x} + \frac{\partial \left( \rho_m hv \right)}{\partial y} = - \sum_{i_s=1}^{n_s}[\rho_{s,i_s} D_{s,i_s})] + \rho_a E_a + \rho^b_{wv} E_{wv},$$
where $D_s$ is the volumetric rate of deposition of solid particles,
$E_a$ is the volumetric air entrainment rate from the atmosphere, and
$E_{wv}$ is the volumetric water vapour entrainment, which could occur
for flows over water basins (sea or lakes). All these rates are defined
per unit surface area, and thus they have units $ms^{-1}$. We assume
that the density $\rho^b_{wv}$ of water vapour ingested into the flow is
not that corresponding to flow temperature, but at boiling temperature.

Introducing the notation $g'$ for the reduced gravity
$g' = [(\rho_m - \rho_a)/\rho_m] g$, the equations for momentum
components are:

$$\label{Eq:xrhomom_cons}
\frac{\partial \left(\rho_m hu\right)}{\partial t} + \frac{\partial }{\partial x}\left(\rho_m hu^2 + \rho_m g' \frac{h^2}{2} \right) + \frac{\partial }{\partial y} \left(\rho_m huv \right) = - \rho_m  g' h \frac{\partial B}{\partial x} + F_x - u \sum_{i_s=1}^{n_s} (\rho_{s,i_s}D_{s,i_s}) ,$$

$$\label{Eq:yrhomom_cons}
\frac{\partial \left(\rho_m hv\right)}{\partial t} + \frac{\partial }{\partial x} \left(\rho_m huv \right) + \frac{\partial }{\partial y}\left(\rho_m hv^2 + \rho_m g' \frac{h^2}{2} \right) = - \rho_m  g'  h \frac{\partial B}{\partial y} + F_{y} -v  \sum_{i_s=1}^{n_s} (\rho_{s,i_s}D_{s,i_s}).$$

Please note that there are no terms associated with air and water vapour
entrainment, because they do not carry any horizontal momentum into the
flow.

Density of the mixture gas components changes with temperature, and flow
temperature $T$ changes with entrainment of external air and solid
particles eroded from the underlying terrain. In addition, part of the
thermal energy of particles lost when the current travels over water
produces steam which can be entrained in the flow. For this reason, with
respect to the classical incompressible shallow water equations, we also
model the total energy budget of the flow, by solving the following
equation for the total mixture specific energy ( sum of internal and
kinetic specific energies): $$\begin{aligned}
\label{Eq:energy_cons}
\nonumber \frac{\partial}{\partial t}\left[  \rho_m h \left( C_v T + \frac{1}{2} \left( u^2+v^2 \right) \right) \right] + \frac{\partial }{\partial x} \left(  \left[ C_v T + \frac{1}{2} \left( u^2+v^2 \right) + g' \frac{h}{2} \right] \rho_m h u \right)   \\
\nonumber \\
+ \frac{\partial }{\partial y} \left(  \left[ C_v T + \frac{1}{2} \left( u^2+v^2 \right) + g' \frac{h}{2} \right] \rho_m h v \right)=-\rho_m  g' h \left( u \frac{\partial B}{\partial x} + v \frac{\partial B}{\partial y} \right)  \\
\nonumber \\
\nonumber  - \frac{1}{2} \left( u^2+v^2 \right) \sum_{i_s=1}^{n_s} (\rho_{s,i_s}D_{s,i_s})  -  \sum_{i_s=1}^{n_s} (\rho_{s,i_s}C_{s,i_s} T D_{s,i_s})  + C_a \rho_a T_a E_a + C_{wv} \rho_{wv}^b T_b E_{wv}.\end{aligned}$$
where $C_v$ is the mass averaged specific heat of the mixture,
$C_{s,i_s}$, $C_a$ and $C_{wv}$ are the specific heats of solid, air and
water vapour, respectively, and $T_{a}$ and $T_b$ are the atmospheric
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
transport equation for the specific thermal energy $C_v T$:
$$\begin{aligned}
\label{Eq:temp_cons}
\nonumber \frac{\partial}{\partial t}\left(  \rho_m h C_v T \right) + \frac{\partial }{\partial x} \left(  C_v T \rho_m h u \right) + \frac{\partial }{\partial y} \left(  C_v T \rho_m h v \right)=  \\
\\
\nonumber  -  \sum_{i_s=1}^{n_s} (\rho_{s,i_s}C_{s,i_s} T D_{s,i_s})  + C_a \rho_a T_a E_a + C_{wv} \rho_{wv}^b T_b E_{wv},\end{aligned}$$
It is also worth to note that the numerical solution of Eqs.
([\[Eq:rhomass_cons\]](#Eq:rhomass_cons){reference-type="ref"
reference="Eq:rhomass_cons"}-[\[Eq:yrhomom_cons\]](#Eq:yrhomom_cons){reference-type="ref"
reference="Eq:yrhomom_cons"},[\[Eq:temp_cons\]](#Eq:temp_cons){reference-type="ref"
reference="Eq:temp_cons"}) does not guarantee that the total energy is
conserved. In the following, for the seek of simplicity, we will use the
temperature equation when writing the system of equations in a more
compact form and in the description of the numerical schemes.

Additional transport equations for the mass of $n_s$ solid classes and
the water vapour are also considered: $$\label{Eq:solidmass_cons}
\frac{\partial \alpha_{s,i_s} \rho_{s,i_s} h}{\partial t} + \frac{\partial \left( \alpha_{s,i_s} \rho_{s,i_s} hu \right)}{\partial x} + \frac{\partial \left( \alpha_{s,i_s} \rho_{s,i_s} hv \right)}{\partial y} = - \rho_{s,i_s} D_{s,i_s} ,\quad i_s=1,\dots,n_s$$

$$\label{Eq:wv_cons}
\frac{\partial \alpha_{wv} \rho_{wv} h}{\partial t} + \frac{\partial \left( \alpha_{wv} \rho_{wv} hu \right)}{\partial x} + \frac{\partial \left( \alpha_{wv} \rho_{wv} hv \right)}{\partial y} = \rho^b_{wv} E_{wv}$$

Finally, the following equation describes the temporal evolution of the
topography: $$\label{Eq:topo_cons}
\frac{\partial B}{\partial t} = \sum_{i_s=1}^{n_s} D_{s,i_s} .$$

Introducing the vector of conservative variables $$\mathbf{Q} = 
    \left(Q_1,\dots,Q_{5+n_s}\right)^T = 
    \left[ 
    \begin{array}{c}
    \rho_m h \\
    \rho_m h u \\
    \rho_m h v \\
    \rho_m h C_v T \\
    \rho_{s_1} \alpha_{s_1} h \\
    \vdots \\
    \rho_{s_n} \alpha_{s_n} h \\
    \rho_{wv} \alpha_{wv} h
    \end{array}\right].$$ it is possible to write the transport
equations in the compact form: $$\label{EQ:SWE_vector2}
\mathbf Q_t+\mathbf F(\mathbf Q)_x+\mathbf G(\mathbf Q)_y=\mathbf S_1(\mathbf Q)+\mathbf S_2(\mathbf Q) +\mathbf S_3(\mathbf Q) ,$$
where the fluxes $\mathbf{F}$ and $\mathbf{Q}$ are
$$\mathbf F(\mathbf Q)=
\left[
\begin{array}{c}
  \rho_m hu    \\
  \rho_m hu^2+\rho_m g' \frac{h^2}{2}  \\
  \rho_m huv \\
  C_v T \rho_m h u \\
  \alpha_{s,1} \rho_{s,1} hu \\
  \vdots \\
  \alpha_{s,n} \rho_{s,n} hu \\
  \alpha_{wv} \rho_{wv} hu
\end{array}
\right]
\quad
\mathbf G(\mathbf Q)=
\left[
\begin{array}{c}
  \rho_m hv    \\
  \rho_m huv  \\
  \rho_m hv^2 + \rho_m g' \frac{h^2}{2} \\
  C_v \rho_m h v \\
  \alpha_{s,1} \rho_{s,1} hv \\
  \vdots \\
  \alpha_{s,n} \rho_{s,n} hv \\
  \alpha_{wv} \rho_{wv} hv
\end{array}
\right],$$ the source terms $\mathbf{S_1}$ and $\mathbf{S_2}$ associated
with the topography/gravitational and friction forces are
$$\mathbf S_1(\mathbf Q) =
\left[
\begin{array}{c}
   0 \\
   - \rho_m  g' h \frac{\partial B}{\partial x} \\
   - \rho_m  g'  h \frac{\partial B}{\partial y} \\
   0 \\
   0 \\
   \vdots \\
   0
\end{array}
\right],\quad 
\mathbf S_2(\mathbf Q) =
\left[
\begin{array}{c}
   0 \\
   F_x\\
   F_y \\
   0 \\
   0 \\
   \vdots \\
   0 
\end{array}
\right]$$

and the source term $\mathbf{S_3}$ associated with deposition and
entrainment is $$\mathbf S_3(\mathbf Q) =
\left[
\begin{array}{c}
   - \sum_{i_s=1}^{n_s}[\rho_{s,i_s} D_{s,i_s}] + \rho_a E_a + \rho_{wv} E_{wv} \\
   - u \sum_{i_s=1}^{n_s} (\rho_{s,i_s}D_{s,i_s}) \\
   - v \sum_{i_s=1}^{n_s} (\rho_{s,i_s}D_{s,i_s}) \\
   - \sum_{i_s=1}^{n_s} ( \rho_{s,i_s} C_{s,i_s} T D_{s,i_s}) + C_a \rho_a T_a E_a  \\
   - \rho_{s,1} D_{s,1}  \\
   \vdots \\
   - \rho_{s,n} D_{s,n}  \\
   \rho_{wv} E_{wv}
\end{array}
\right].$$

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
