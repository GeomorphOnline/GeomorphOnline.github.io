---
topic: hillslope

title: "Mohr-Coulomb failure and landsliding"
layout: single
permalink: /hillslope/mohr_coulomb/

# Includes author profile in sidebar
author: Andrew Wickert
author_profile: true
---

*Landslides occur when driving forces, modified by slope and rainfall, overcome resisting forces, which depend on pore-fluid pressure and cohesive strength of the hillslope.*

## Learning Goals

* Understand Mohr-Coulomb failure
* Know the driving and resisting forces for landslides
* Understand the concept of "incipient failure"

## Mohr-Coulomb Failure

The approach used here, in which I compare driving (weight, slope) and resisting (frictional + cohesive - pore-fluid) stresses is called Mohr-Coulomb failure analysis.

## Video

<iframe width="560" height="315" src="https://www.youtube.com/embed/YYef6ynK2F4" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

Note: a few corrections to the video, all of which are made in the course notes.

1. Around 6:36, the thickness of the block, $$h$$, must be measured perpendicular to the slope for $$\sigma = \rho g h \cos\theta$$ and $$\tau = \rho g h \sin\theta$$ to hold. If you instead measure the vertical depth $$H$$ to the plane of failure, these become $$\rho g H \cos^2\theta$$ and $$\rho g H \sin\theta \cos\theta$$.
2. Around 10:10, $$f_w$$ is best read as the fraction of the block's thickness that is saturated, below a water table. A soil whose pores are only partly filled holds its water under suction, which adds strength rather than removing it.
3. Around 23:53, the pore-fluid pressure is $$f_w \rho_w g h \cos\theta$$, without a factor of porosity. It therefore *more than* negates the additional weight of the water when computing the frictional resisting forces: $$\sigma_\mathrm{eff} = (1 - \lambda_p)(\rho_s - f_w \rho_w) g h \cos\theta$$, where $$\rho_s$$ is the density of the solid grains. Wet still leads to failure, and more so.
4. Around 15:18, Byerlee's law gives a coefficient of friction of about 0.85 at the low stresses of hillslopes (0.6 applies above about 200 MPa). The value of 0.6 that I use is that of loose sand.

## Notes

[These are the typeset course notes for the whole hillslope unit, including the second half of what was covered in hillslopes (the same PDF as on the introduction page).](/assets/notes/02_03_Hillslopes.pdf)

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
