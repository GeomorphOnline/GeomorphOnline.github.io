---
topic: hillslope

title: "Parabolic Hilltops"
layout: single
permalink: /hillslope/parabolic_hilltops/

# Includes author profile in sidebar
author: Andrew Wickert
author_profile: true
---

*Why are hilltops round? More specifically, why are they parabolic?*

## Learning Goals

* Rounded hilltops are the rule in nature.
* Derive how this is consistent with hillslope diffusion.
* Gain intuition for how hills steepen with higher river incision rates and lower hillslope diffusivity.
* Gain practice in separating variables to solve differential equations.

## Videos

### Pictorial and descriptive introduction

<iframe width="560" height="315" src="https://www.youtube.com/embed/T9dFOF-_LyM" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### Parabolic hilltop derivation

<iframe width="560" height="315" src="https://www.youtube.com/embed/FQpEeyWsVNo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

Note: the derivation in this video carries two sign slips that cancel each other. Around 4:13, the diffusion equation should read $$\partial z/\partial t = +k_m\, \partial^2 z/\partial x^2$$ (with a minus sign, it would sharpen hilltops instead of rounding them), and an eroding surface lowers, so $$\partial z/\partial t = -\dot{\varepsilon}$$. Together, these give the same result as in the video: $$\dot{\varepsilon} = -k_m\, \mathrm{d}^2 z/\mathrm{d}x^2$$ and $$z = z_0 - (\dot{\varepsilon}/2k_m)\, x^2$$. Around 21:32, the second constant of integration is a new constant, $$C_1$$. And $$k_m$$ here is the hillslope diffusivity that the course notes call $$k_\mathrm{hs}$$.

## Notes

[PDF of the parabolic hilltop derivation from the above video](/assets/notes/parabolic_hilltops_derivation.pdf)


<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
