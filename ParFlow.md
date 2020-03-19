[Website](https://parflow.org/)

* 3D spatially-distributed groundwater flow, surface flow, land surface processes including evapotranspiration and snow
* used for idealised and real domains, hydrological process studies, forecasting and climate change, hindcasting, data assimilation
* kinematic equation for surface flow, implicitly coupled to Richards' equation
* parallelises beyond 100000 cores
* can be coupled to land surface ([NCAR Community Land Model](http://www.cesm.ucar.edu/models/clm/)) and atmospheric models ([WRF](https://www.mmm.ucar.edu/weather-research-and-forecasting-model)), forms part of [TerrSysMP](https://www.terrsysmp.org) coupled Earth system model

## Under development
* AMR using [p4est](http://www.p4est.org)
* Scaling beyond 400000 cores
* CUDA support
* [Reactive transport](https://en.wikipedia.org/wiki/Reactive_transport_modeling_in_porous_media)
* [JUBE](http://www.fz-juelich.de/ias/jsc/EN/Expertise/Support/Software/JUBE/_node.html) benchmarking, workflow reproducibility
* Water management and interventions (pumping, irrigation, diversions)