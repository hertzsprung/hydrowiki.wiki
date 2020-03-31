**[Arduino et al. 2005](https://doi.org/10.5194/hess-9-280-2005)**, part of the [Advances in Flood Forecasting Special Issue in HESS](https://www.hydrol-earth-syst-sci.net/special_issue57.html)

* probability of total boreal winter precip exceeding 2s.d. above normal will increase five-fold over parts of northern Europe over the next 100 years ([Palmer and Räisänen 2002](https://doi.org/10.1038/415512a))
* flood forecast improvements rely on longer lead times and increased skill level in NWP rainfall: convection-resolving NWP models should alleviate under-prediction of convective rainfall and orographically-forced rainfall
* flood forecast systems combine hydrological models (data-driven or conceptual; or process-oriented and spatially-distributed) with hydraulic models to simulate propagation throughout the drainage network; all driven by precip, temperature and evaporation, radar data and gauging networks
* arguably big difference for real-time flood forecasting in small, flashy catchment compared to large river basins (e.g. Po, Rhine, Danube)
* data-driven hydrological models strongly rely on calibration, makes it difficult to cope with land use changes, etc; process-based models "more likely to represent the cause-effect relationships"
* process-oriented hydrological models have potential for predictions in ungauged basins (where calibration may not be feasible)
* LISFLOOD-FP is an extension module of LISFLOOD, both preferred for flood forecasting in large river basins (why?)

## Uncertainty quantification
"Quantifying uncertainty is increasingly relevant as political pressure mounts to provide medium to long-term flood forecasts from NWP"

* [Hunter et al. 2005](https://doi.org/10.5194/hess-9-412-2005) use GLUE with LISFLOOD-FP, find friction parameter is largest uncertainty for 2D diffusion wave solver for low-lying areas
* [Pappenberger et al. 2005](https://doi.org/10.5194/hess-9-381-2005) also use GLUE with model chain: ensemble NWP -> LISFLOOD -> LISFLOOD-FP

## Operational flood forecasting
* Information fails to reach target audience: management/human/social problems in chain of communication