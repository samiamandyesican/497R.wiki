A basic wing is a loft between two or more airfoils.

## Wingspan and Span
The wingspan is the 2D lateral projection of a wing. The span is distance of wingspan from tip to tip. As a result, vertical distance influences wing length, but not wingspan. So for flexible wings, it may be necessary to specify the loading that the span is measured at. 

### Sweep
Sweep, $\Lambda$, is a shear angle measured at the quarter-chord line. Doesn't have to be constant and instead may be a distribution.

### Dihedral
Dihedral, $\phi$, is a rotation angle that also need not be constant along the wing.

### Chord
Chord, $c$, is rarely constant. The root chord is $c_r$ and the tip chord is $c_t$.

![image](https://github.com/samiamandyesican/497R/assets/164415085/72cb093d-f002-4dd5-bb76-631e7f11b842)

### Twist
Twist, $\theta$, is generally measured at the quarter-chord (see figure)

![image](https://github.com/samiamandyesican/497R/assets/164415085/8ae2bb04-8c7e-4700-97e7-c1979f440209)

### Reference Area
Reference area $S_{ref}$ is the area used for normalization (blue trapezoids below)

![image](https://github.com/samiamandyesican/497R/assets/164415085/a2f01903-1aee-40da-b753-75a08acd5441)

### Aspect Ratio
Given by: $AR = \frac{b^2}{S_{ref}}$

![image](https://github.com/samiamandyesican/497R/assets/164415085/4448d656-d798-4a33-8279-f1f75df01a8c)

### Taper Ratio
Given by: $\lambda = \frac{c_t}{c_r}$ and is how much the chord changes. Modern transport aircraft typically have a taper ratio of around 0.2.

### Mean Geometric Chord and Mean Aerodynamic Chord
*Geometric* (not used very much): $\bar{c} = \frac{S_{ref}}{b}$  
*Aerodynamic chord* (typically used as length scale in Reynolds number calculations)c:
```math
c_{mac} = \frac{2}{S} \int_0^{b/2} c^2 dy
```
where
```math
S = 2 \int_{0}^{b/2} c dy
```
For linearly tapered wings this integral evaluates to:
```math
c_{mac} = \frac{2}{3}\left( c_r+c_t-\frac{c_r c_t}{c_r+c_t} \right)
```

![image](https://github.com/samiamandyesican/497R/assets/164415085/d105146a-2daf-4809-9e52-cd488d1ed052)
