Here, we present some numerical simulations reproducing literature benchmarks and showing the capability of the numerical code to properly model the sub-critical and super-critical regimes, and the transition between them. Following Goutal (1997), Delestre et al. (2013) and Michel-Dansac et al. (2016), we simulate a steady
one-dimensional flow in a 25 m domain with a parabolic bump on the bottom, where the topography is given by 

$$B(x) = \left \lbrace
    \begin{array}{ll}
         0.2-0.05(x-10)^2 & 8 < x < 12 \\
         0 & elsewhere  
    \end{array}
    \right.$$

The flow travels in the $x-$direction ($u>0$ m/s, $v=0$ m/s), with
constant density (for simplicity $\rho=1$ kgm$^{-3}$) and constant
temperature (energy equation is not needed). Furthermore, no friction,
mass entrainment and deposition are considered for the test cases
presented in this section. With these assumptions, in the steady state
regime, we can derive from the equations for coensrvation of mass and momentum the following simpler governing equations:

$$\left\lbrace
    \begin{array}{l}
        \displaystyle\frac{\partial (hu)}{\partial x}=0   \\
         \\
         \displaystyle\frac{\partial }{\partial x}\left(hu^2 +\frac{1}{2}  g' h^2 \right) =  - g' h \frac{\partial B}{\partial x}
    \end{array}
    \right.$$ 
    
By expanding the derivative on the left-hand side of the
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
flows we can prescribe all flow variables at the inlet. 


### REFERENCES

*Delestre, O., Lucas, C., Ksinant, P.-A., Darboux, F., Laguerre, C., Vo, T.-N.-T., James, F., and Cordier, S.: SWASHES: a compilation of shallow water analytic solutions for hydraulic and environmental studies, International Journal for Numerical Methods in Fluids, 72, 269–300, 2013*

*Goutal, N.: Proceedings of the 2nd workshop on dam-break wave simulation, Department Laboratoire National d’Hydraulique, Groupe Hydraulique Fluviale, 1997.*

*Michel-Dansac, V., Berthon, C., Clain, S., and Foucher, F.: A well-balanced scheme for the shallow-water equations with topography, Computers & Mathematics with Applications, 72, 568–593, 2016*