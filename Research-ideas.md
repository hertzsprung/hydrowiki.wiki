I should focus on the interface between flooding and NWP at the national (UK) scale
* two-way exchange of water between land and atmosphere: rainfall, evaporation, transpiration, interception
* bring together and blur the boundaries between NWP, coastal, ocean, land surface, hydrology and inundation modelling (Earth system approach)

## Questions
* why is continuous hydrodynamic modelling desirable? ([Bates 2012](https://doi.org/10.1002/hyp.9374))
* whi is momentum conservation important for national-scale flood risk analysis? ([Bates 2012](https://doi.org/10.1002/hyp.9374))

## Computational
Faster, bigger domain/higher resolution, more numerical accuracy not really needed?

* Unified hydrodynamic modelling across catchments [bigger domain]
  * potentially relevant to surface water modelling ([Beven et al. 2015](https://doi.org/10.1007/s11430-014-5003-4))
* Reduced precision [faster]
* Parallel-in-time [faster]
* Mixed FV1/DG2 [faster]
* HPC-grade model: MPI/OpenMP/CUDA [faster/bigger domain]

### Interactive modelling
* Flood model with interactive GUI, user can edit model setup (e.g. modify DEM to add flood defences or culverts) and get realtime feedback
* Want fast, coarse estimates, then progressively refine somehow
* To make this fast, maybe parallel-in-time could help
* Mixed precision compute fits perfectly here, too
* Interactive AI-assisted hydroconditioning would fit nicely as well 😃
* Also JPEG-style frequency interlacing: can it be done with PDEs? could wavelets be relevant here?

## More physically realistic
Argument whether or not this is useful, given lack of quality observations for validation, but can still serve a purpose as exploratory tool ([Hrachowitz and Clark 2017](https://doi.org/10.5194/hess-21-3953-2017))
* OS MasterMap land use
  * land classification for spatially-varying friction, infiltration properties
* OS MasterMap water network in hydrodynamic modelling
  * sounds like sewer network coupling?
  * improve model drainage through explicitly representation of water network
* Two-way atmosphere-hydro coupling
  * Explicit rain-on-grid and evapotranspiration processes
* Include more human influences: water abstraction, dam control, irrigation, sluice gates

### Hydroconditioning
DEM blockage detection and removal: hydro-conditioning (could use ML techniques, or find thalweg, detect where watercourse gets interrupted by railway/roadway)
User would still be in control: computer would just highlight potential problems and suggest fixes
JBA's surface water forecast needed over 90,000 manual DEM corrections over two months! ([Blair et al., 2019](https://doi.org/10.1016/j.envsoft.2019.104521))

### Gauge position adjustment
Experience from Eden catchment tells me: gauge positions are often inaccurate (and overly precise), often positioned on river bank, or in a nearby car park!  This is something that should be adjusted automatically: move gauge point a little bit to get best match between model and observations.
Also potential discrepancies between DEM and river gauge elevation data (which might use a different terrain elevation)

## Data assimilation
* Inverse identification of blockages
* Adjust river gauge positioning based based on matching model and observations, accounting for errors in both