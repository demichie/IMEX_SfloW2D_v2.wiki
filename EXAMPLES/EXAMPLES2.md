Here, we present some numerical simulations reproducing literature
benchmarks and showing the capability of the numerical code to properly
model the sub-critical and super-critical regimes, and the transition
between them. Following @goutal1997proceedings
[@delestre2013swashes; @michel2016well], we simulate a steady
one-dimensional flow in a 25 m domain with a parabolic bump on the
bottom, where the topography is given by $$B(x) = \left\{
    \begin{array}{ll}
         0.2 - 0.05(x-10)^2& 8<x<12 \\
         0& elsewhere  
    \end{array}
    \right.$$

The flow travels in the $x-$direction ($u>0$ m/s, $v=0$ m/s), with
constant density (for simplicity $\rho=1$ kgm$^{-3}$) and constant
temperature (energy equation is not needed). Furthermore, no friction,
mass entrainment and deposition are considered for the test cases
presented in this section. With these assumptions, in the steady state
regime, we can derive from Eqs.
([\[Eq:rhomass_cons\]](#Eq:rhomass_cons){reference-type="ref"
reference="Eq:rhomass_cons"}-[\[Eq:xrhomom_cons\]](#Eq:xrhomom_cons){reference-type="ref"
reference="Eq:xrhomom_cons"}) the following simpler governing equations:
$$\left\{
    \begin{array}{l}
        \displaystyle\frac{\partial (hu)}{\partial x}=0   \\
         \\
         \displaystyle\frac{\partial }{\partial x}\left(hu^2 +\frac{1}{2}  g' h^2 \right) =  - g' h \frac{\partial B}{\partial x}
    \end{array}
    \right.$$ By expanding the derivative on the left-hand side of the
momentum equation, we obtain:
$$u\frac{\partial u}{\partial x} + g' \frac{\partial h}{\partial x} = g' \frac{\partial B}{\partial x}$$
and, by substituting the expression of $\partial u/\partial x$ computed
from the mass equation, we have
$$\left( 1 - \frac{u^2}{g'h}\right) \frac{\partial h}{\partial x} = -\frac{\partial B}{\partial x}$$
which, written in terms of the Richardson number $Ri$, gives
$$\label{EQ:Ri_regimes}
    \left( 1 - \frac{1}{Ri}\right) \frac{\partial h}{\partial x} = -\frac{\partial B}{\partial x}\qquad or\qquad  \left( 1 - Ri \right) \frac{\partial}{\partial x}(h+B) = \frac{\partial B}{\partial x}.$$
According to these equations, the sub-critical or super-critical regime
determines whether flow thickness $h$ and free surface $h+B$ increases
or decreases as the fluid ascends the upstream slope of the topography.
It is also important to observe that in super-critical flows, upstream
conditions fully determine the flow immediately downstream, while in
sub-critical flows changes in downstream conditions affect the flow
upstream. From a numerical point of view, this is important when
prescribing flow boundary conditions, because only for supercritical
flows we can prescribe all flow variables at the inlet. We remark here
that the test cases presented in this section are not meant to be
representative of real dilute PDCs conditions, but they have been chosen
to show the capability of the numerical model to properly simulate
different flow regimes and their transitions.

![image](./figures/exampleSuper_1000_0024_B.pdf){width="8.5cm"}
![image](./figures/exampleSuper_1000_0024_u.pdf){width="8.5cm"}
![image](./figures/exampleSub_1000_0024_B.pdf){width="8.5cm"}
![image](./figures/exampleSub_1000_0024_u.pdf){width="8.5cm"}

The first test case we present is a flow where an influx from the left
with $h=1$ m and $u=10$ m/s, resulting in a super-critical regime
($Ri<10^{-2}$), are prescribed. As previously stated, the super-critical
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
