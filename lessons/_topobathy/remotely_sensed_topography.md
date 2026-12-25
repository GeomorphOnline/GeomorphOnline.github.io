---
topic: topobathy

title: "Remotely sensed topography"
layout: single
permalink: /topobathy/remotely_sensed_topography/

# Includes author profile in sidebar
author: Andrew Wickert
author_profile: true
---

## Learning Goals

* Know what SRTM is, and that it revolutionized our knowledge of Earth's topography when it was flown on the Space Shuttle Endeavour in 2000.
* Understand how LiDAR works, know what it is, and learn how it gives us information about Earth's surface and topography.

## Shuttle Radar Topography Mission (SRTM)

Even though this video looks like it was cut by a 16-year-old, it is the most informative that I could find available on the Internet! (I watched the whole thing, and it's good.) Learn about how the first near-global, high-resolution (30--90 m) topographic data set was created. Locally, these data are superseded by newer and higher-resolution data sets, and newer global data sets such as the [Copernicus DEM](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM) are now often preferred, but SRTM remains a benchmark against which many of these others are compared, and a active and pervasively used data product.

<iframe width="560" height="315" src="https://www.youtube.com/embed/NjypOcYGuQ4" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## Light Detection and Ranging (LiDAR)

Laser scans, primarily from airborne platforms (as described in the video from the National Ecological Observatory Network, NEON) is the best way to create high-resolution (~1 m horizontal grid spacing) maps of the land surface. Pardon the 3rd-grade humor in the video: its description of the technology and its applications is very accurate.

<iframe width="560" height="315" src="https://www.youtube.com/embed/EYbhNSUnIdU" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

Part of this video is about visualizing vegetation with multiple laser returns. Geomorphologists most often use the *last* return, which is usually the ground-surface return; bare-earth elevation models are built from the returns that processing software classifies as ground. If ground-cover vegetation is too thick, this return might be above the actual land surface. But most commonly, true ground returns are obtained, and (if the climate is favorable) many LiDAR flights are taken after leaves are down (but before snow is on) to obtain the best-possible set of ground returns.

Places to download airborne LiDAR data include:
* [OpenTopography](https://opentopography.org/), which hosts an incredible wealth of research-quality LiDAR data. Their [interactive map download portal](https://portal.opentopography.org/datasets) shows all hosted data sets.
* [MnTopo](http://arcgis.dnr.state.mn.us/maps/mntopo/), the state of Minnesota's airborne LiDAR topography visualization and download center
* [The National Map](https://apps.nationalmap.gov/downloader/), the USGS portal for its 3D Elevation Program (3DEP) LiDAR and elevation models across the United States


<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
