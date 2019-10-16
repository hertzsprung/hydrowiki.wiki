[Mason et al. 2010](https://doi.org/10.1002/9781444324846.ch11) ([preprint](http://centaur.reading.ac.uk/1648/))

Data requirements:
1. Model bathymetry, including floodplain DEM and channel bathymetry
2. Time series of channel flows (discharge or river stage)
3. Roughness coefficients
4. Observation data for model calibration, validation and assimilation

Rural floodplains need 0.5m vertical accuracy and 10m mesh spacing, although river channels, embankments and levees need ~10cm vertical accuracy and 2m mesh spacing.  Urban floodplains need 0.05m vertical accuracy and 0.5m mesh spacing ([Smith et al. 2006](http://fcerm.net/sites/default/files/resources/ur3-signed.pdf)).

Buildings, vegetation, embankments, bridges, culverts and hedges all important, too.

## DTM
Data can come from:
* cartography
* ground survey
* aerial photogrammetry
* interferometric SAR
* lidar
* sonar channel bathymetry, which can be merged with floodplain data ([Horritt et al. 2006](https://doi.org/10.1016/j.jhydrol.2006.02.016))

## Roughness
* Spatial roughness maps can be derived from satellite data ([Wilson and Atkinson 2007](https://doi.org/10.1002/hyp.6584)), lidar ([Mason et al. 2007](https://doi.org/10.1002/hyp.6343)), or Ordnance Survey  data ([Ozdemir et al. 2013](https://doi.org/10.5194/hess-17-4015-2013)) 

## Mesh spacing
Typically the mesh is coarser than the available data, leading to the need for sub-grid parameterisation, or a porosity treatment of buildings ([Bates 2000](https://doi.org/10.1002/1099-1085(20000815/30)14:11/12%3C2073::AID-HYP55%3E3.0.CO;2-X)).

## Observation data from remote sensing
* SAR observations of flood area have at most ~90% accuracy due to measurement and processing uncertainties
* Stage observations will be measured directly by SWOT, or can be derived by combining flood area observations with a DTM

## Future outlook
* SAR observations continue to improve, allowing further data assimilation studies
* Fusion of airborne lidar with terrestrial lidar, Ordnance Survey data
* Explore trade-offs between grid and sub-grid representation of urban-scale features
* with DTMs and flood observations improving, gauging river/flood velocities is perhaps the dominant uncertainty