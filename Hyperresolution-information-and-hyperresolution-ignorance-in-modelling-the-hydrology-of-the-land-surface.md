[Beven et al. 2015](https://doi.org/10.1007/s11430-014-5003-4)

* PDEs are suitable for modelling atmospheric flow, but not for subsurface heat and water transport, where far less is known
* Hyperresolution simulations can look realistic, but are not necessarily accurate, which can be misleading
* at hyperresolution, more feedback of uncertainties/misinformation between land-atmosphere fluxes in coupled modelling

* controversially, EA 2013 flood maps at 2m resolution identified some high risk properties far away from rivers
* each model runs 7100 6km × 6km tile (each tile has 9 million cells) with rainfall calculate by exceedance probability, hydraulic GPU SWE model, presumably JFlow: 64 billion cells in total

More info from [Blair et al., 2019](https://doi.org/10.1016/j.envsoft.2019.104521):
* over 70,000 simulations total
* over 91,000 manual corrections to the 2m DEM
* 2 months for data preparation, one month simulation time using 100 GPUs