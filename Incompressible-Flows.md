Exactly what it sounds like. Here's some special equations for incompressible flows:
```math
\begin{align*}
    \frac{d \rho}{d t} = \frac{\partial \rho}{\partial t} + \nabla \rho \cdot \vec{V} &= 0 \\
    \nabla \cdot \vec{V} &= 0
\end{align*}
```

- The first term tells us about the change in density of the entire fluid, while the second term describes the influence of fluid movement on the density of the fluid. For an incompressible fluid, it doesn't have to be constant density (it could be two different fluids mixed together, but both would have to be incompressible on their own). 

Also the pressure coefficient results in:
```math
C_p = 1 - \left(\frac{V}{V_{\infty}} \right)^2
```
* Thus at the stagnation point $C_p = 1$.