1. How to decide whether a model is fit for purpose
2. How to improve process representations in hydrological models
3. How to take advantage of '[[Models of Everywhere]]'

* better forcing data and validation data is needed:
  * uncertainties in point quantities: rainfall, discharge (especially maxima), evapotranspiration, and at catchment-scale: snowmelt, water storage
  * uncertainties in interpolation (between point data) and extrapolation (rating curves)
* hydraulic models can be used to estimate rating curves, useful for overbank flows, but sensitive to roughness parameter

* DEMs are useful, but still require some treatment of vegetation, buildings, walls, hedges; sinks need infilling, channels need burning in; how to determine catchment boundaries
* new measurement techniques are desired: e.g. gravity anomaly technique for measuring total water storage over an area
* distinction between *simulation* models (to understand and test the science) and *forecast* models (for decision-making): simulation models should not use data assimilation to correct model deficiencies, but DA is helpful for forecasting (I don't really understand this distinction)
* want to predict flow (celerities) and transport (conservative transport), where celerities are often faster than velocities (not sure what's meant here, it's not SWE terminology, it's hydrology terminology)
* [[Representative Elementary Watershed framework]]: comprising mass, energy and momentum balance equations

* antecedant conditions important for flash floods
* [Freeze and Harlan 1969]() advocate measuring model parameters rather than calibrating them
* Mike Abbott wrote SWE hydraulic model packages DHI MIKE
