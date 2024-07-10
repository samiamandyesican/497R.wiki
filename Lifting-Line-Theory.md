Based on using infinitely many horseshoe shaped Vortex Filaments. 

![image](https://github.com/samiamandyesican/497R/assets/164415085/ae2aef41-90e8-4061-a046-e31a21658eaf)

## Fundamental equation of lifting line theory:
![image](https://github.com/samiamandyesican/497R/assets/164415085/cbd6fbc2-8bca-4368-b7e5-29230a7debe4)

![image](https://github.com/samiamandyesican/497R/assets/164415085/3078dc20-3331-4cf2-81b1-ff6659375000)

![image](https://github.com/samiamandyesican/497R/assets/164415085/5b5576c5-1773-4d6d-b1c1-695e1c7f0774)


## Elliptic Lift Distribution
Efficient design from an induced drag point of view. Where $L_0$ is the max circulation at the middle of the wing:
```math
\begin{align*}
\Gamma (y) &= \Gamma_0 \sqrt{1- \left( \frac{y}{b/2} \right)^2} \\
L &= C_L \frac{1}{2} \rho V_{\infty}^2S \\
\Gamma_0 &= \frac{2v_{\infty}SC_L}{b \pi} \\
w(\theta) &= - \frac{\Gamma_0}{2b}
\end{align*}
```
This means that *an elliptic lift distribution produces constant downwash along the wing*. 

Induced drag (where A is the reference area):
```math
C_{Di} = \frac{C_L^2}{\pi (AR)}
```

Multiplying by dynamic pressure gives drag:
```math
D_i = \frac{L^2}{q_{\infty}\pi b^2}
```

![image](https://github.com/samiamandyesican/497R/assets/164415085/cf415914-a271-4a73-9a7f-5cc17f31cd41)

The induced drag is constant if $c(y)\alpha{y}$ is elliptical (for example, constant twist, elliptical chord distribution).

## General Lift Distribution
Uses fourier series under the assumption of a small angle. Also uses *collocation method*, choosing N points long the span.  
```math
\begin{align*}
C_L &= A_1 \pi (AR) \\
C_{Di} &= \frac{C_L^2}{\pi (AR) e_{inv}} \\
D_i &= \frac{L^2}{q\pi b^2 e_{inv}}
\end{align*}
```
Where $e_{inv}$  is the *inviscid span efficiency*

### Inviscid span efficiency
*Inviscid span efficiency* can be considered a measure of how close a lift distribution is to elliptic. All planar distributions will have $e_{inv} \leq 1$. A nonplanar lift distribution can increase it to be greater than 1. A is aspect ratio.
```math
e_{inv} = \left( \sum_{n=1}^N n \left( \frac{A_n}{A_1} \right)^2 \right)^{-1} = \frac{C_L^2}{\pi A C_{Di}}
```

### Coefficients of Lift, Drag, and Moment
```math
\begin{align*}
C_L &= \frac{L}{\frac{1}{2} \rho V_{\infty}^2 S} \\
C_D &= \frac{D}{\frac{1}{2} \rho V_{\infty}^2 S} \\
C_M &= \frac{M}{\frac{1}{2} \rho V_{\infty}^2 Sc}
\end{align*}
```
where $S$ is the reference area and $c$ is the chord length. For a finite wing $C_L = m ( \alpha_0 - \alpha - \alpha_i)$ where $m$ is the lift-curve slope for small angles of attack (since the downwash induces a velocity).