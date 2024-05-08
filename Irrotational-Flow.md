Definition:

```math
\nabla \times \vec{V} = 0
```

If this is true then we can simplify our representation from a three-dimensional velocity vield to a one-dimensional scalar function:

```math
\vec{V} = \nabla \phi
```

Requirements:
- flow field is inviscid
- only conservative forces (like gravity)

If the flow flow is *also* incompressible then $` \nabla \cdot \vec{V} = 0 \implies \nabla \cdot \nabla \phi = 0 `$. or...
```math
\nabla^2 \phi = 0
```
This is Laplace's equation. It is linear and therefore the vector fields follow the principle of *suporposition* :)

This is the basis of **panel methods** that are widely used in applied aerodynamics. Applies in 2D and 3D for both steady and unsteady flows. 