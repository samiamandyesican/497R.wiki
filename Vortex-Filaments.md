A *vortex filament* is a vortex line-segment.

**Assumptions for Laplace's equation (potential flow):**  
- incompressible
- irrotational

### Line vortex:
- Infinite line vortex: $|V| = \frac{\Gamma}{2 \pi r}$
- Semi-infinite line vortex (only extends in one direction) at its end (only vortex on one side of the plane): $|V| = \frac{\Gamma}{4 \pi r}$

![image](https://github.com/samiamandyesican/497R/assets/164415085/839ed533-9b07-44f9-8687-d9510aa0d0f2)

## Vortex Filaments

If we assume incompressible flow with 0 divergence, using the Biot-Savart Law we end up with curl $\vec{\omega} = - \nabla ^2 \vec{A}$ which is Poisson's equation and we end up with
```math
\vec{V} = \frac{\Gamma}{4\pi} \int \frac{d \vec{l} \times \vec{r}}{|r|^3}
```

Note that since this is a path integral, the vortex filament can take any arbitrary curved shape. The direction $\vec{l}$ points in the direction of positive circulation.  

If we assume a straight line we can get
```math
V_{\theta} = \frac{\Gamma}{4\pi h} (\cos \theta_1 - \cos \theta_2)
```

![image](https://github.com/samiamandyesican/497R/assets/164415085/786efd60-2580-49ca-92cc-c01e2c1430db)

### Helmholtz's vortex theorems
The math gives us that *the circulation along a vortex filament must be constant*, in other words a filament cannot just suddenly end in a fluid, so segments must form a closed path or extend to infinity.

### Simple Modeling
See figure. For an impulsively accelerating wing the 'starting' vortex is observable, but other than that the trailing vortexes typically extend to infinity (*horseshoe vortex*). This model gives infinite downwash at the tips and constant circulation along the wing, which is not true to reality.

![image](https://github.com/samiamandyesican/497R/assets/164415085/7099efc2-660b-4b4a-8fac-cee4ff3b6a80)

![image](https://github.com/samiamandyesican/497R/assets/164415085/da91a30a-d464-4edc-bd58-b164f32be61c)

