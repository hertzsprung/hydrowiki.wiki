## Computational
* Unified hydrodynamic modelling across catchments
  * potentially relevant to surface water modelling ([Beven et al. 2015](https://doi.org/10.1007/s11430-014-5003-4))
* Reduced precision
* Parallel-in-time
* Mixed FV1/DG2
* HPC-grade model: MPI/OpenMP/CUDA

## Coupling
* Two-way atmosphere-hydro coupling
  * Explicit rain-on-grid and evapotranspiration processes

## Data
* OS MasterMap land use
  * land classification for spatially-varying friction, infiltration properties
* OS MasterMap water network in hydrodynamic modelling
  * sounds like sewer network coupling?
  * improve model drainage through explicitly representation of water network

* Include more human influences: water abstraction, dam control, irrigation, sluice gates

## Data assimilation
* Inverse identification of blockages