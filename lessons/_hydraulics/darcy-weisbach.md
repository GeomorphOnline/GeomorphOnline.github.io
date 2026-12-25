---
topic: hydraulics

title: "Flow velocity: Darcy--Weisbach Friction Factor and Equation"
layout: single
permalink: /hydraulics/darcy-weisbach/

# Includes author profile in sidebar
author: Andrew Wickert
author_profile: true
---

*A friction coefficient, $$C_f$$, relates shear velocity to mean flow velocity; the Darcy--Weisbach friction factor is $$f = 8 C_f$$.*

## Learning Goals

* See the Darcy--Weisbach equation as the Chézy equation rearranged ($$C_f = 1/C_z^2$$), written so that it gives the bed shear stress from the mean flow velocity.

## Useful Equations

For quick reference; see course notes and video for derivation:

$$\tau_b = \rho C_f \bar{u}^2 = \rho u_\tau^2$$

Therefore,

$$u_\tau^2 = C_f \bar{u}^2$$ 

$$\bar{u} = \frac{1}{\sqrt{C_f}} u_\tau$$

## Course notes

[Flow mechanics PDF](/assets/notes/05_Flow.pdf)

## The Darcy--Weisbach Equation and the Friction Coefficient, $$C_f$$

<iframe width="560" height="315" src="https://www.youtube.com/embed/rhVyWRdH_Ck" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

Note: in this video, I call $$C_f$$ the Darcy--Weisbach friction factor. $$C_f$$ is a dimensionless friction coefficient; the Darcy--Weisbach friction factor itself is $$f = 8 C_f$$, which comes from writing the bed shear stress as $$\tau_b = \rho f \bar{u}^2 / 8$$. So, in its usual form, $$\bar{u} = \sqrt{8/f}\, u_\tau$$.

<br/>
<br/>

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
