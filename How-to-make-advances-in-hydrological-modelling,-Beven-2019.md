**[Article](https://doi.org/10.2166/nh.2019.134)**

1. How to decide whether a model is fit for purpose
2. How to improve process representations in hydrological models
3. How to take advantage of '[[Models of Everywhere]]': fine resolution O(1 metre) predictions which local stakeholders can relate to and provide feedback on (as opposed to global 'hyperresolution' at O(1 km)).

* better forcing data and validation data is needed:
  * uncertainties in point quantities: rainfall, discharge (especially maxima), evapotranspiration, and at catchment-scale: snowmelt, water storage
  * uncertainties in interpolation (between point data) and extrapolation (rating curves)
* hydraulic models can be used to estimate rating curves, useful for overbank flows, but sensitive to roughness parameter

* DEMs are useful, but still require some treatment of vegetation, buildings, walls, hedges; sinks need infilling, channels need burning in; how to determine catchment boundaries
* new measurement techniques are desired: e.g. gravity anomaly technique for measuring total water storage over an area
* distinction between *simulation* models (to understand and test the science) and *forecast* models (for decision-making): simulation models should not use data assimilation to correct model deficiencies, but DA is helpful for forecasting
* here's a clearer distinction, it's like weather forecasting versus climate modelling: it's OK for DA to make up for model deficiencies for real-time forecasting into the near future (like NWP), but we need reliable process representation for predicting impact of future change (like climate change)
* "forecasters have been satisfied with using data assimilation to get better forecasts, and simulation modellers have been satisfied with using calibration to ... find an optimal model"
* can we assimilate "soft" data from local stakeholders?
* want to predict flow (celerities) and transport (conservative transport), where celerities are often faster than velocities (not sure what's meant here, it's not SWE terminology, it's hydrology terminology)
* [[Representative Elementary Watershed framework]]: comprising mass, energy and momentum balance equations

* antecedant conditions important for flash floods
* [Freeze and Harlan 1969](https://doi.org/10.1016/0022-1694(69)90020-1) advocate measuring model parameters rather than calibrating them
* Mike Abbott wrote SWE hydraulic model packages DHI MIKE
