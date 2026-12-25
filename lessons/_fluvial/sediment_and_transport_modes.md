---
topic: fluvial

title: "Sediment in rivers and modes of sediment transport"
layout: single
permalink: /fluvial/sediment_and_transport_modes/

# Includes author profile in sidebar
author: Andrew Wickert
author_profile: true
---

*Sediment can move along the bed, in low suspension, or high in the flow.*

## Learning Goals
* Know the major modes of sediment transport.
* Gain intuition into what these modes look like and how they interact (or don't) with the bed.
* Connect your knowledge of fluid flow to understand why the Rouse Number describes the sediment-transport mode.

## Definitions

* **Bed load**: Sediment that rolls, slides, or saltates (jumps/bounces) along or near the bed.
* **Suspended load**: Sediment that rides higher in the water column for some time; it may then may come back to rest on the bed, or may be carried high in the flow for a long time.
* **Bed material load**: The bed load and portion of the suspended load that falls back to the bed; literally, the transported load of all material that interacts and exchanges with the river bed.
* **Wash load**: Sediment that is carried easily by the water and does not interact with the bed. This is an extreme case of suspended load.
* **Dissolved load**: Dissolved material within the flow.

## Sediment in rivers

### Suspended and wash load delivery to the sea

![Connecticut River](https://eoimages.gsfc.nasa.gov/images/imagerecords/52000/52059/groton_tm5_2011245.jpg)

The Connecticut River sends significant suspended sediment (suspended load + wash load) to Long Island Sound.

### Sediment motion in a large flume

Enjoy this classic video from [SAFL](https://www.safl.umn.edu/). Note that besides the gravel being discussed, suspended finer particles are whizzing by.

<iframe width="560" height="315" src="https://www.youtube.com/embed/lSAxgUoAmk4" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### Fine gravel transport in a tiny tidal river

<iframe width="560" height="315" src="https://www.youtube.com/embed/jpexS4-9IF0" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### Sand and gravel transport in a rapid flow

Recall that shear stress is proportional to $$\frac{\mathrm{d}u}{\mathrm{d}z}$$. Therefore, this high-velocity but shallow flow, whose velocity goes from zero at the bed to a high value over a short distance, can exert significant shear stress on the bed and move sediment. Equivalently, $$\tau_b = \rho g h S$$ is large because the slope is steep.

<iframe width="560" height="315" src="https://www.youtube.com/embed/lFh8u7xmzr0" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## Sediment transport modes

### Animated diagram

This animated diagram of modes of sediment transport, while brief, provides the key definitions.

<iframe width="560" height="315" src="https://www.youtube.com/embed/Hbr7nJphz0Y" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### Description of some modes of sediment transport

If you want a bit more than is supplied above, this description of sediment transport includes:
* Two methods of bed-load transport: rolling/sliding and saltation
* Suspended-load transport
* Dissolved-load transport
It does not include wash load.

As always, when watching these UK-style physical geography videos, replace "energy" with "shear stress".

<iframe width="560" height="315" src="https://www.youtube.com/embed/X6t5BCtwvZs" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

### What determines sediment-transport modes?

* Sediment falls back to the bed at a settling velocity, $$w_s$$. This is a terminal velocity -- that is, the velocity at which the forces pulling the particle downward are balanced by upwards drag, such that the particle stops accelerating.
* Sediment is concentrated near the bed, and this is mixed upwards into the flow at a rate given by turbulent mixing -- $$\kappa u_\tau$$. Recall from earlier that $$u_\tau$$ is the shear velocity and $$\kappa$$ is von Kármán's constant.

Combining these provides the Rouse Number, $$P$$, a dimensionless number providing the ratio of the rate at which particles settle to the rate at which turbulence mixes them upwards:

$$P = \frac{w_s}{\kappa u_\tau}$$

As the Rouse number becomes higher, the settling velocity wins, and the material turns into bed load. As the Rouse number becomes lower, the material becomes carried as suspended load. Approximate boundaries are: bed load for $$P > 2.5$$; about half suspended for $$1.2 < P < 2.5$$; fully suspended for $$0.8 < P < 1.2$$; and wash load for $$P < 0.8$$.

<br/>

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
