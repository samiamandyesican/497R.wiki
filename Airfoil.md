<img width="272" alt="image" src="https://github.com/samiamandyesican/497R/assets/164415085/da971c94-2127-47a9-bbf3-1087c978a29c">

The **freestream** $` V_{\infty} `$ is thought of as the fluid infinitely far away from the airfoil. **Lift** $`L`$ acts perpendicular to the freestream and **drag** $`D`$ acts in the direction of the freestream. The **normal force** $`N`$ acts normal to the body (not to be confused with lift).

```math
\begin{align*}

L &= N \cos \alpha - A \sin \alpha \\
D &= N \sin \alpha + A \cos \alpha

\end{align*}
```

The **angle of attack** $\alpha$ is defined as the angle between the freestream and the chord line (or some other reference line of the vehicle). 

![image](https://github.com/samiamandyesican/497R/assets/164415085/b9cdcbfc-72ea-4c58-a540-7f24a0d1ceb0)

Normalizing coefficients for 3 dimensions (where $S$ is a reference area):

- Coefficient of drag, $` C_D = \frac{D}{ \frac{1}{2} \rho V^2_{\infty} S } `$
- Coefficient of lift, $` C_L = \frac{L}{ \frac{1}{2} \rho V^2_{\infty} S } `$
- Coefficient of pitching moment, $` C_M = \frac{M}{ \frac{1}{2} \rho V^2_{\infty} S c } `$ where c is an additional reference length (e.g. chord for an airfoil)

Normalizing coefficients for 2 dimensions (where c is a reference length):

- Coefficient of drag, $` c_{ d } = \frac{d}{ \frac{1}{2} \rho V^2_{\infty} c } `$
- Coefficient of lift, $` c_{ \ell } = \frac{\ell}{ \frac{1}{2} \rho V^2_{\infty} c } `$
- Coefficient of moment, $` c_{ m } = \frac{m}{ \frac{1}{2} \rho V^2_{\infty} c^2 } `$

![image](https://github.com/samiamandyesican/497R/assets/164415085/62f5c50a-9b7a-416d-ae5a-306a0184db20) 
![image](https://github.com/samiamandyesican/497R/assets/164415085/0a13f128-85dc-4fa6-91b2-45de48f95c59)

The Moment curve should plot as a relatively straight horizontal line.

## Thin Airfoil Theory
We want to simulate an arbitrary geometry using superposition of elementary solutions to the Laplace Equations.

We can describe an airfoil using $y_u(x)$ for the upper surface and $y_l(x)$ for the lower surface. Therefore the thickness and camber are given by...
```math
\begin{align*}
t(x) &= y_u(x) - y_l(x) \\
\bar y (x) &= \frac{1}{2} (y_u(x) + y_l(x))
\end{align*}
```

**NOTE:** When we refer to thickness or camber we generally mean the maximum thickness or camber divided by the chord length. 

**NOTE:** In thin airfoil theory we make an assumption called the *Kutta condition*.

## Airfoil Polar

The polar of an airfoil is just a graph of its data over a range of angles of attack. The slope of coefficient of lift with respect to angle of attack is theoretically a maximum of $2\pi$. The image below shows several polars of a 4412 airfoil, with different Reynold's numbers.

![image](https://github.com/samiamandyesican/497R/assets/164415085/350c247e-87b0-42de-91df-fe79637408cc)
