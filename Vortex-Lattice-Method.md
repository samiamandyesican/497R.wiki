Essentially a simplified implementation of a 3D panel method. Each panel has a horseshoe vortex. Assumes that lifting surfaces are flat (not curved) and changes in twist are handled in the boundary condition and not the geometry. Can be represented with multiple flat surfaces (can be in different planes, eg. winglets). Makes same assumptions as 2D Panel method (using lumped vortex method , pg. 63; flow tangency, pg. 137).

![image](https://github.com/samiamandyesican/497R/assets/164415085/1c892d5e-847e-4059-b79a-ff474107263e)

### Weissinger formulation 
Only spanwise panels are used, appropriate for high aspect ratio wings where chordwise pressure distribution is less significant in obtaining an accurate lift distribution.  

## Near-Field Forces and moments
Computed using Kutta-Joukowski theorem, $$\vec{F}  = \rho \vec{V_i} \times \vec{\Gamma}$$

Often we assume scenarios are symmetric with no sideslip, rotation, or gusts. We also can often treat self-induction as having a negligible effect on lift and moment, and just calculate it for drag using the far-field method. This gives:
```math
L = \rho V_{\infty} \sum_i \Gamma_i(y_{i+1}-y_i)
```
for each panel.

This method also assumes (sort of, see page 145) that drag does not contribute significantly to pitching moment. 

## Far-field induced drag
![image](https://github.com/samiamandyesican/497R/assets/164415085/fc622882-2efb-4281-a58b-64bf5d3c58e4)
![image](https://github.com/samiamandyesican/497R/assets/164415085/1dcbf686-9d71-4591-a800-9232b0dc4f03)


